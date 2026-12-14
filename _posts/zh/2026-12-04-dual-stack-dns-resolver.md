---
title: "递归 DNS 解析器中的双栈迭代与缓存隔离"
date: 2026-12-04 01:20:23 +0800
lang: zh
translation_id: dual-stack-dns-resolver
permalink: /zh/2026/12/dual-stack-dns-resolver/
featured: true
excerpt: "查询 AAAA 记录时，解析器可以通过 IPv4 联系权威服务器。以一条委派为例，分析根地址轮换、胶水缺失、ECS 缓存与并发刷新。"
description: "查询 AAAA 记录时，解析器可以通过 IPv4 联系权威服务器。以一条委派为例，分析根地址轮换、胶水缺失、ECS 缓存与并发刷新。"
tags: [DNS, Rust, IPv6, DNSSEC]
---

客户端查询 AAAA 记录，递归解析器通过 IPv6 联系到根服务器，随后却需要寻找一台权威服务器的 IPv4 地址。三个步骤各有自己的地址族选择。把客户端请求的记录类型直接当作上游传输协议，会让原本可达的域名解析失败。

以下示例来自一个支持多出口的 Rust 递归解析器。并发数量和出口策略是该实现的选择，便于解释一次查询如何沿着委派继续推进。

## 根查询的三个并发位置

如果根提示文件先列出全部 IPv4 地址，再列出 IPv6 地址，直接取前三个候选会让 IPv6 长期缺席首轮查询。解析器把两类地址分别轮换，优先各取一个，第三个位置由两类地址交替使用。某一族可用地址不足时，由另一族补齐。

下面用 Python 还原首轮候选选择。输入是模拟地址，代码只排列候选，不发送请求。

```python
def first_wave(v4, v6, turn):
    def rotate(items):
        offset = turn % len(items) if items else 0
        return items[offset:] + items[:offset]

    pools = [rotate(v6), rotate(v4)]
    picks = []
    for family in (0, 1, turn % 2, 0, 0, 1, 1):
        if pools[family]:
            picks.append(pools[family].pop(0))
        if len(picks) == 3:
            break
    return picks

v4 = ["192.0.2.1", "192.0.2.2"]
v6 = ["2001:db8::1", "2001:db8::2"]
assert first_wave(v4, v6, 0) == [v6[0], v4[0], v6[1]]
assert first_wave(v4, v6, 1) == [v6[1], v4[1], v4[0]]
assert first_wave(v4, [], 0) == v4
```

三是每轮并发上限。首轮没有可用结果时，解析器还能在超时预算内尝试后续候选。根查询允许使用另一地址族的系统路由，收到委派后则恢复原有出口绑定。根服务器能够通过 IPv6 访问，并不意味着后续权威查询也能使用这条路径。

## 委派中只有 IPv6 胶水

假设后续查询绑定 IPv4 出口，父区返回如下委派。这里省略 TTL 等无关字段。

```text
QUESTION    www.child.example.org.  IN AAAA
AUTHORITY   child.example.org.      IN NS    ns.child.example.org.
ADDITIONAL  ns.child.example.org.   IN AAAA  2001:db8:10::53
```

先检查委派是否沿目标名称进入更深的子区。普通父区返回的附加地址还要属于被委派区域，并且名称必须出现在 NS 记录中。示例中的 AAAA 符合名称条件，但不能用于已绑定的 IPv4 出口。

解析器会在剩余查询预算内继续查找 `ns.child.example.org.` 的 A 记录。若通过其他有效委派或缓存得到了 `192.0.2.53`，便可通过 IPv4 向它查询原始 AAAA。若没有可用地址，也没有其他路径可以解析该 NS，查询应在预算内失败。反复跟随相同委派只会形成循环。

根区有一个需要单独处理的情况。顶级域的名称服务器可能位于另一个顶级域下。该实现允许根应答为委派明确列出的 NS 提供跨顶级域地址，仍会忽略无关的附加记录。

## 同一条查询的缓存边界

两个客户端查询同一个域名，若使用不同运营商出口，可能获得不同的 CDN 答案。请求携带 EDNS Client Subnet（ECS）时，网段还会影响上游选址。只用域名和类型作为缓存键，会把一次选址结果带到另一条线路。

下面的模型保留线路、显式 ECS 和 DNSSEC 检查禁用位（CD）。输入限定为普通 ASCII 域名和合法网段。实际实现还区分白名单策略及显式验证选项。

```python
from ipaddress import ip_network

def answer_key(name, qtype, route, ecs=None, cd=False):
    subnet = str(ip_network(ecs, strict=False)) if ecs else None
    return (name.lower().rstrip("."), qtype.upper(), route, subnet, cd)

q = ("www.example.org", "AAAA")
a = answer_key(*q, "east", "192.0.2.7/24")
assert a == answer_key(*q, "east", "192.0.2.9/24")
assert a != answer_key(*q, "west", "192.0.2.7/24")
assert a != answer_key(*q, "east", "192.0.2.7/24", cd=True)
assert a != answer_key(*q, "east")
```

这里归一化的是显式请求前缀。没有 ECS 的请求使用独立的键。该示例只描述本地缓存隔离，没有模拟上游返回的 ECS 作用域。CD 位需要独立处理，因为允许跳过验证的请求可能获得未经验证的数据。

## 缓存刷新也要使用同一边界

后台刷新任务用缓存作用域和问题键查找正在执行的请求。已有刷新时，后续请求订阅同一完成通知。若只用域名合并任务，即使最终写入不同缓存，也可能等待一条与自身线路无关的查询。

刷新路径还要处理悬空的 CNAME。若只获得别名而没有目标记录，解析器先沿原客户端的线路补齐别名链，成功后再更新缓存。否则一次后台刷新就可能把原本完整的缓存覆盖成半条链。

这几处边界可以分别验证。轮换根提示文件的顺序，检查两种地址族能否进入首轮。将后续查询限制为 IPv4，验证仅有 IPv6 胶水时能否补查 A 记录。最后保持域名不变，只修改线路、ECS 或 CD 位，检查上一次答案能否被错误复用。
