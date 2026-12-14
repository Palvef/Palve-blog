---
title: "如何在镜像站里优雅地“点击房子”——ClickHouse 重复请求查询优化"
date: 2026-08-09
lang: zh
translation_id: clickhouse-on-a-mirror
permalink: /zh/2026/08/clickhouse-on-a-mirror/
description: "镜像站 ClickHouse 查询优化实例，涵盖候选 IP 筛选、热门 URL 复核、双栈网段过滤与仓库分享率。"
featured: true
excerpt: "先筛选候选 IP，再统计热门 URL。24 小时日志查询从 65.88 秒降至 4.67 秒。结合分段下载案例，分析哪些地址可能漏选，以及如何复核。"
tags: [ClickHouse, Grafana, SQL, Mirrors, HTTP]
---

镜像站的重复请求面板只显示前 50 个地址，查询一天的日志却需要 65.88 秒。主要开销来自排序之前的分组聚合。即使某个 IP 只请求过一次公钥文件，原查询仍为它维护一份热门 URL 统计。将这一步推迟到候选地址筛选之后，同一面板的查询耗时降至 4.67 秒。

[访问日志迁移记录]({% post_url zh/2026-08-08-mirror-logs-es-to-clickhouse %})介绍了 30 秒聚合表的设计。重复下载分析需要同时保留客户端地址和完整 URL，查询仍从 `mirrorlog.access_log` 明细表开始。以下域名、地址和请求均为示例，性能数据来自原面板的复测记录。

## URL 重复率与分段下载

面板将同一地址访问次数最多的 URL 称为热门 URL。该 URL 的请求次数占这个地址总请求数的比例，即面板中的重复率。

以 `192.0.2.7` 下载 `mirror.example.org/iso/dvd-1.iso` 为例。文件大小为 4 GiB，八条请求都返回 HTTP 206，每条发送 512 MiB。以下查询按时间还原请求序列。

```sql
SELECT
    event_time, status, body_bytes_sent,
    request_time, user_agent
FROM mirrorlog.access_log
WHERE event_time >= toDateTime('2026-08-01 00:00:00', 'UTC')
  AND event_time <  toDateTime('2026-08-02 00:00:00', 'UTC')
  AND http_host = 'mirror.example.org'
  AND repo = 'iso'
  AND client_ip = toIPv6('::ffff:192.0.2.7')
  AND url = '/iso/dvd-1.iso'
ORDER BY event_time
LIMIT 100
```

八次请求的 URL 完全相同，重复率为 100%，累计发送量恰好等于文件大小。八个互不重叠的分段和同一分段的八次重试都能产生这组结果。日志中的 `body_bytes_sent` 只记录长度。判断区间是否重叠，还需要请求头 `Range` 和响应头 `Content-Range`。

因此，重复率适合筛选待复核的地址。仅凭这一指标自动封禁，会误伤正常的并行下载。

## 先筛选候选地址，再统计热门 URL

按分钟预聚合的收益取决于分组后还剩多少行。取一天的 18,981,586 条请求，按分钟、IP 及面板筛选维度分组，仍有 15,235,444 组，约占原始行数的 80%。每组还需额外保存 URL 统计状态，因此没有为这类查询单独建表。

实际优化调整了聚合顺序。第一阶段按请求量等指标选择候选地址，第二阶段只为候选计算 `approx_top_k`。下面的简化版按总请求数选候选，再按热门 URL 的估算请求次数排名。两个阶段共用同一个 `hits` 定义，保证站点、仓库和时间范围一致。

```sql
WITH hits AS
(
    SELECT client_ip, url, body_bytes_sent
    FROM mirrorlog.access_log
    WHERE event_time >= toDateTime('2026-08-01 00:00:00', 'UTC')
      AND event_time <  toDateTime('2026-08-02 00:00:00', 'UTC')
      AND http_host = 'mirror.example.org'
      AND repo = 'iso'
),
candidates AS
(
    SELECT client_ip
    FROM hits
    GROUP BY client_ip
    ORDER BY count() DESC, client_ip
    LIMIT 100000
)
SELECT
    client_ip,
    count() AS requests,
    sum(body_bytes_sent) AS bytes_sent,
    approx_top_k(1, 10)(url)[1] AS hot,
    round(100 * hot.2 / requests, 2) AS pct
FROM hits
WHERE client_ip IN (SELECT client_ip FROM candidates)
GROUP BY client_ip
ORDER BY hot.2 DESC, client_ip
LIMIT 50
```

`hot.1` 是热门 URL，`hot.2` 是对应的估算请求次数。上例返回 `('/iso/dvd-1.iso',8,0)`，占比为 100%。

生产面板默认只展示同一 URL 至少出现 100 次的地址，最低可选阈值为 10 次。示例省略了聚合后的 `HAVING` 条件，便于观察八次分段请求。实际查询的候选上限为展示行数的 100 倍，且至少为 100,000。

两个阶段的排名可能相反。地址 A 请求了 200 个不同文件，地址 B 请求同一个文件 150 次。第一阶段 A 排在前面，两个地址都入选时，第二阶段 B 排在前面。若切换到按重复比例排序，第一阶段以总请求数除以估算的不同 URL 数作为初筛指标，第二阶段才计算热门 URL 占比。

这种方法牺牲了候选集之外的召回能力。在固定时间窗口下，候选版与全量版返回的前 50 个 IP 或网段集合一致。改用重复率排序时，请求量较低但重复率很高的地址仍可能落在候选集之外。

## 对单个地址精确复核

选定候选 IP 后，直接按 URL 分组即可得到准确的请求次数。窗口函数在 `LIMIT` 之前计算分母，避免只用前十个 URL 的请求量计算占比。

```sql
SELECT
    url,
    count() AS hits,
    countIf(status = 206) AS partial_responses,
    sum(body_bytes_sent) AS sent,
    round(100 * hits / sum(hits) OVER (), 2) AS pct
FROM mirrorlog.access_log
WHERE event_time >= toDateTime('2026-08-01 00:00:00', 'UTC')
  AND event_time <  toDateTime('2026-08-02 00:00:00', 'UTC')
  AND http_host = 'mirror.example.org'
  AND repo = 'iso'
  AND client_ip = toIPv6('::ffff:192.0.2.7')
GROUP BY url
ORDER BY hits DESC, url
LIMIT 10
```

若先在 `WHERE` 中限定单个 URL，分母也会被限制到该文件，重复率将恒为 100%。文件过滤适用于还原请求序列，复核占比时应保留同一地址下的全部 URL。

## 双栈网段的聚合与筛选

明细表用 IPv6 列统一存储两种地址。按 IPv4 /24、IPv6 /64 汇总时，`cutIPv6` 分别清除映射地址的最后 1 字节和原生 IPv6 地址的最后 8 字节。函数的第一个长度参数对应原生 IPv6。

```sql
SELECT
    cutIPv6(client_ip, 8, 1) AS network_ip,
    count() AS requests,
    uniqExact(client_ip) AS addresses,
    sum(body_bytes_sent) AS sent
FROM mirrorlog.access_log
WHERE event_time >= toDateTime('2026-08-01 00:00:00', 'UTC')
  AND event_time <  toDateTime('2026-08-02 00:00:00', 'UTC')
  AND http_host = 'mirror.example.org'
  AND repo = 'iso'
GROUP BY network_ip
ORDER BY sent DESC
LIMIT 50
```

点击网段时，Grafana 对视图中按相同前缀长度生成的网段列做等值筛选。手工输入 CIDR 时，查询调用 `mirror_ip_in_cidr` 判断客户端地址是否属于指定网段。IPv4 映射地址比原地址多 96 位前缀，因此 `192.0.2.0/24` 对应 `::ffff:192.0.2.0/120`。原生 IPv6 直接使用自身前缀，如 `2001:db8:42::/64`。

```sql
SELECT
    isIPAddressInRange('::ffff:192.0.2.7', '::ffff:192.0.2.0/120') AS inside,
    isIPAddressInRange('::ffff:198.51.100.7', '::ffff:192.0.2.0/120') AS outside
```

结果分别为 1 和 0。切换地址粒度时，链接还需保留仓库、状态码和时间范围，否则汇总表与下钻明细无法直接核对。

## 仓库分享率的分母

仓库分享率等于所选时间范围内的响应正文总量除以仓库当前大小。日志和仓库目录的更新频率不同，下面先按仓库汇总流量，再关联目录中的最新记录。仓库大小缺失或为零时，分享率返回 NULL。

```sql
SELECT
    traffic.repo,
    traffic.sent,
    catalog.size_bytes,
    round(100.0 * traffic.sent / nullIf(catalog.size_bytes, 0), 2)
        AS share_pct
FROM
(
    SELECT repo, sum(body_bytes_sent) AS sent
    FROM mirrorlog.access_log
    WHERE event_time >= toDateTime('2026-08-01 00:00:00', 'UTC')
      AND event_time <  toDateTime('2026-08-02 00:00:00', 'UTC')
      AND http_host = 'mirror.example.org'
    GROUP BY repo
) AS traffic
LEFT JOIN
(
    SELECT repo, size_bytes
    FROM mirrorlog.repository_catalog FINAL
) AS catalog USING (repo)
ORDER BY traffic.sent DESC
```

例如，100 GiB 的仓库中有一张 4 GiB 的 DVD 镜像。该文件完整下载 30 次，单个文件就能贡献 120% 的分享率。这个指标描述内容的累计分发量，不能据此推断有多少用户下载了完整仓库。回查历史时间段时，还需考虑仓库大小在此期间的变化。

## 面板复测结果

2026 年 8 月 9 日通过 Grafana 数据源复测，查询范围均为 24 小时。表中记录的是该次端到端耗时。记录未注明当次排序字段、筛选阈值及是否命中 30 秒查询缓存，不能据此推算其他条件下的延迟。

| 面板 | 优化前 | 优化后 |
| --- | ---: | ---: |
| 重复请求 | 65.88 秒 | 4.67 秒 |
| 高 URL 离散度 | 38.81 秒 | 1.72 秒 |
| 流量异常 IP | 39.62 秒 | 1.82 秒 |

重复请求面板的 ClickHouse 查询峰值内存由约 64.5 GiB 降至约 5–12 GiB。其余两个面板的优化来自地域字段聚合方式的调整。原查询用 `topKIf` 统计出现最频繁的国家和城市，调整后用 `argMaxIf` 取最近一次非空值。一个网段覆盖多个地区时，两种口径可能返回不同结果，表中的地域只代表最近的观测值。
