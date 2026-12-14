---
title: "一次 Redis 超时引发的 NGINX Stream 性能排查"
date: 2026-12-07 23:53:11 +0800
lang: zh
translation_id: nginx-stream-backpressure
permalink: /zh/2026/12/nginx-stream-backpressure/
featured: true
excerpt: "Redis 已回包，NGINX Worker 却仍在遍历 rsync 缓冲区链。沿着 Stream 过滤器检查载荷复制、下载配额和慢客户端背压。"
description: "Redis 已回包，NGINX Worker 却仍在遍历 rsync 缓冲区链。沿着 Stream 过滤器检查载荷复制、下载配额和慢客户端背压。"
tags: [NGINX, njs, rsync, Linux, Performance]
---

镜像站曾出现一批 Redis 超时。对齐回包时间和 NGINX 侧的超时记录后，排查范围缩小到了一个时间段。Redis 已经返回数据，负责这条连接的 Worker 却迟迟没有处理响应。

同一进程还在转发 rsync 下载。perf 采样指向 Stream 过滤器处理缓冲区链的路径。两个协议没有业务依赖，但它们的回调会占用同一个事件循环。

## 超时记录能说明什么

一次操作可以拆成三个时刻。请求发出、响应到达本机、应用处理响应。前两个时刻的间隔包含网络和服务端处理时间。后两个时刻的间隔还受到进程调度、事件循环和其他回调的影响。

这里有一个值得单独验证的假设。若 Worker 在一次下载回调中消耗过多 CPU，即便客户端和 Redis 之间的网络往返很快，其他就绪事件仍要等待。复现时让一个 Worker 同时服务慢速 Stream 连接和一个固定返回短响应的 HTTP 入口，就能观察这种影响，不必让 HTTP 请求实际访问 Redis。

这个对照只能检验事件循环是否受到影响。定位原故障仍需要结合当时的回包时间和采样栈。仅凭一条超时日志无法计算缓冲区遍历占了多少时间。

## 协议解析与字节计量的分界

[rsync 排队实现]({% post_url zh/2026-09-04-nginx-njs-rsync-queue %})需要读取版本行和模块名，还要处理后端的问候语。握手结束后，下载配额只需要知道本次准备发送多少字节、剩余额度是多少。

原先通过 JavaScript 接收每段载荷再转发，即使回调只访问 `data.length`，模块在调用回调前也已经为数据准备了缓冲区。慢客户端不能立即消费输出。此时，原缓冲区能否继续由代理跟踪，决定了下游的阻塞能否及时传回上游。

[Stream 模块补丁](https://github.com/Palvef/hernet-pkgs/blob/a1f7aa096a668cac760da7968948382c7ae83a03/scripts/patch_njs_stream_guard.py#L40-L93)增加了同步的 `downstreamGuard` 事件。这是定制 njs 模块的扩展，示例需要加载带此补丁的模块。以下用每个会话 17 字节的局部计数器展示接口，实际按 IP 共享的额度另行记账。

```javascript
function filter(s) {
    let remaining = 17;
    s.on('downstreamGuard', (length, last) => {
        const allowed = Math.min(remaining, length);
        remaining -= allowed;
        return allowed;
    });
}

export default { filter };
```

JavaScript 收到长度和结束标志。返回整数必须落在零到当前长度之间。返回 `undefined` 表示允许整段通过。回调内不能发送数据，也不能返回 Promise。C 层复用原缓冲区，按允许的长度调整末尾位置，交回下游过滤器。这里省掉的是向 JavaScript 复制载荷的步骤，整个网络传输仍有其他数据复制。

## 额度恰好落在缓冲区边界

第一块有 16 字节、第二块有 2 字节时，第二次回调只允许通过 1 字节。补丁在允许长度小于当前缓冲区长度时截断本块，标记最终输出并停止读取上游。若第一块恰好有 17 字节，整块都可通过，下一块非空数据才会得到 0 的返回值。

下面的 Python 模型验证字节边界，不模拟连接关闭和事件调度。

```python
def check_tail(chunks, limit):
    output = bytearray()
    for chunk in chunks:
        n = min(limit - len(output), len(chunk))
        output.extend(chunk[:n])
        if n < len(chunk):
            break
    return bytes(output)

assert check_tail([b"a" * 32], 17) == b"a" * 17
assert check_tail([b"a" * 16, b"bc"], 17) == b"a" * 16 + b"b"
assert check_tail([b"a" * 17, b"bc"], 17) == b"a" * 17
```

这个差异会影响测试方法。只检查接收字节总量，无法发现过滤器把第二块的尾字节误当成首字节。测试使用不同的字节内容，同时验证输出是原始数据的连续前缀。

## 怎样验证慢客户端下的背压

仓库里的[回归测试](https://github.com/Palvef/hernet-pkgs/blob/a1f7aa096a668cac760da7968948382c7ae83a03/tests/stream-guard.py#L26-L72)用单个 Worker 运行两个 Stream 入口和一个 HTTP 入口。慢客户端每次最多读取 16 KiB，随后等待 2 ms。持续 8 秒的测试中，另一个客户端在每次 HTTP 探测后等待 50 ms，再发下一次请求。

测试要求慢连接实际收到超过 1 MiB 的数据，HTTP 请求没有失败，单次探测最长耗时低于 500 ms。独立的配额连接必须恰好收到 17 字节，测试末尾还会检查 Worker 的 RSS 是否低于 64 MiB。

这些数字是测试门槛。末尾读取的一次 RSS 无法代表峰值，单 Worker 探测也不能替代生产环境的延迟分布。这个用例同时检查下载进度、配额边界和其他连接的响应能力。
