---
title: "镜像站访问日志从 Elasticsearch 迁移至 ClickHouse"
date: 2026-08-08
lang: zh
translation_id: mirror-logs-es-to-clickhouse
permalink: /zh/2026/08/mirror-logs-es-to-clickhouse/
description: "镜像站访问日志迁移实践，涵盖 PIT 分页、JSONEachRow 批量写入、按分钟对账及 30 秒聚合状态校验。"
featured: true
excerpt: "用 PIT 游标处理同毫秒分页，按分钟核对回填差异，再用完整的 24 小时窗口验证 ClickHouse 聚合结果。"
tags: [Elasticsearch, ClickHouse, Vector, Grafana, Mirrors]
---

镜像站访问日志早期主要用于按 URL 检索请求。随着 Grafana 面板逐步增加，最频繁的查询变成了按仓库汇总流量、按状态码统计请求量，以及在不同时间范围内估算独立 IP 数。这些查询的共同特征是扫描时间跨度长，读取的列却很少。

迁移到 ClickHouse 后，Vector 解析 NGINX 的 JSON 日志并写入明细表 `mirrorlog.access_log`，历史数据由 Python 脚本从 Elasticsearch 回填。迁移验收分两步进行。先核对 ES 与 ClickHouse 的请求明细，再验证明细表与预聚合表能否给出一致的统计结果。

## 历史数据的分页边界

回填按 UTC 时间切分，采用左闭右开区间。若实时采集从 01:00 开始，最后一个历史批次只处理 `[00:00, 01:00)`。明细表以 `DateTime64(3, 'UTC')` 保存毫秒级时间，但同一毫秒内的请求仍可能分散在相邻两页。

以下为模拟的分页边界。前两条位于第 1 页末尾，第三条位于第 2 页开头。

```text
00:00:29.123  192.0.2.7    mirror.example.org  /linux/repodata/repomd.xml
00:00:29.123  2001:db8::8  mirror.example.org  /iso/dvd-1.iso
00:00:29.123  192.0.2.9    mirror.example.org  /linux/Packages/a.rpm
```

仅用时间戳定位下一页，严格大于会漏掉第三条，大于等于则会重复读取前两条。回填脚本在同一个 PIT（Point in Time）内按 `@timestamp` 和 `_shard_doc` 排序，并将最后一条命中的完整 `sort` 数组传给 `search_after`。

下面将单个时间窗口的处理逻辑简化为一个函数。`es_json` 封装已认证的 ES 请求，`insert` 在批次写入成功后返回。示例额外检查超时和分片失败，避免用不完整的响应推进游标。

```python
def backfill(es_json, insert, since, until, batch=5000):
    pit = es_json("POST", "/mirror_log-*/_pit?keep_alive=5m")["id"]
    cursor = None
    try:
        while True:
            body = {
                "size": batch,
                "pit": {"id": pit, "keep_alive": "5m"},
                "sort": [{"@timestamp": "asc"}, {"_shard_doc": "asc"}],
                "query": {"range": {"@timestamp": {
                    "gte": since, "lt": until
                }}},
                "_source": FIELDS,
                "track_total_hits": False,
            }
            if cursor is not None:
                body["search_after"] = cursor
            result = es_json("POST", "/_search", body)
            pit = result.get("pit_id", pit)
            if result.get("timed_out") or result["_shards"]["failed"]:
                raise RuntimeError("Incomplete Elasticsearch page")
            hits = result["hits"]["hits"]
            if not hits:
                break
            insert([transform(h["_source"]) for h in hits])
            cursor = hits[-1]["sort"]
    finally:
        es_json("DELETE", "/_pit", {"id": pit})
```

PIT 标识可能随响应更新，下一页查询和最终关闭操作都使用最近一次返回的标识。游标只在该 PIT 内使用。进程中断后，需要依据已写入的数据划定重跑区间。

## 字段映射与批量写入

历史索引的 `clientip` 映射到 ClickHouse 的 `client_ip`。下面保留后续查询涉及的主要字段，显式将 IPv4 转成 IPv4 映射地址，IPv6 保留原值。示例对必填字段采用严格校验，缺少时间、地址或字节数的记录会中断当前批次，便于核实源数据。

```python
from ipaddress import ip_address

FIELDS = ["@timestamp", "clientip", "http_host", "repo", "url",
          "status", "body_bytes_sent", "request_time", "http_user_agent"]

def transform(src):
    ip = ip_address(src["clientip"])
    return {
        "event_time": src["@timestamp"],
        "client_ip": f"::ffff:{ip}" if ip.version == 4 else str(ip),
        "http_host": src["http_host"],
        "repo": src.get("repo") or "",
        "url": src["url"],
        "status": int(src["status"]),
        "body_bytes_sent": int(src["body_bytes_sent"]),
        "request_time": float(src["request_time"]),
        "user_agent": src.get("http_user_agent") or "",
    }
```

使用 `JSONEachRow` 时，每行对应一个 JSON 对象。认证头由调用端提供，连接地址与凭据无需出现在脚本里。下例使用 ClickHouse HTTP 接口的默认空响应确认写入。

```python
import json
from urllib.parse import urlencode
from urllib.request import Request, urlopen

def write_batch(endpoint, headers, rows):
    if not rows:
        return
    params = urlencode({
        "query": "INSERT INTO mirrorlog.access_log FORMAT JSONEachRow",
        "date_time_input_format": "best_effort",
        "input_format_defaults_for_omitted_fields": "1",
    })
    data = "".join(json.dumps(row) + "\n" for row in rows).encode()
    req = Request(endpoint.rstrip("/") + "/?" + params, data=data,
                  headers={**headers, "Content-Type": "application/x-ndjson"})
    with urlopen(req, timeout=180) as response:
        result = response.read()
        if result.strip():
            raise RuntimeError("Unexpected INSERT response")
```

将已绑定连接参数的 `write_batch` 作为回调传入分页函数即可。历史索引未记录的封禁原因使用表中 `reasons` 列的默认空数组。统计规则命中率时，应从日志开始采集该字段的日期算起。

明细表使用普通 `MergeTree`，按天分区，以 `event_time` 排序。排序键不保证唯一。HTTP 客户端超时后，服务端仍可能已经完成写入，直接重试存在重复导入风险。

## 批次写入超时后的恢复边界

假设第一页最后一条记录的时间是 `00:00:29.123`，写入后客户端未收到响应。从目标表的 `max(event_time)` 之后继续，会漏掉下一页同毫秒的 RPM 请求。从该毫秒重新导入，又可能重复写入前两条记录。原 PIT 关闭后，旧游标也不能消除这种歧义。

先暂停受影响区间的回填，其他时间范围继续实时采集。对不确定批次，按毫秒时间、客户端地址、请求方法、站点、URL、状态码和字节数分组，逐组比较两侧的出现次数。上面的精简映射省略了请求方法，按此核对时需在两侧补齐。相同字段可能对应多次真实请求，缺少稳定事件 ID 时，计数相等仍不能证明逐行相同。

无法确认差异来源时，建议在独立暂存表重建整个已结束区间，与源数据核对后再安排替换。受影响的 30 秒桶还需单独检查。直接替换明细表的数据分区不会重新触发插入型物化视图。

## 按分钟核对两个数据源

ES 端通过 `date_histogram` 按 UTC 分钟聚合，ClickHouse 端使用相同的时间边界和时间格式。以下两条查询覆盖同一个小时。

```json
{
  "size": 0,
  "query": {"range": {"@timestamp": {
    "gte": "2026-08-01T00:00:00Z",
    "lt": "2026-08-01T01:00:00Z"
  }}},
  "aggs": {"by_time": {"date_histogram": {
    "field": "@timestamp", "fixed_interval": "1m",
    "time_zone": "UTC", "min_doc_count": 1
  }}}
}
```

```sql
SELECT
    formatDateTime(toStartOfMinute(event_time),
                   '%Y-%m-%dT%H:%i:%S.000Z', 'UTC') AS bucket,
    count() AS rows
FROM mirrorlog.access_log
WHERE event_time >= toDateTime('2026-08-01 00:00:00', 'UTC')
  AND event_time <  toDateTime('2026-08-01 01:00:00', 'UTC')
GROUP BY bucket
ORDER BY bucket
FORMAT JSON
```

对账脚本取两侧时间键的并集，将缺失的分钟按零处理。若只遍历 ES 返回的时间键，ClickHouse 单侧多出的分钟会被忽略。

```python
def mismatches(es_result, ch_result):
    es = {b["key_as_string"]: b["doc_count"]
          for b in es_result["aggregations"]["by_time"]["buckets"]}
    ch = {r["bucket"]: int(r["rows"]) for r in ch_result["data"]}
    for minute in sorted(es.keys() | ch.keys()):
        left, right = es.get(minute, 0), ch.get(minute, 0)
        if left != right:
            yield minute, left, right, right - left
```

以下模拟结果中，两个方向的偏差恰好抵消。

```text
2026-08-01T00:00:00.000Z  es=100  ch=99   delta=-1
2026-08-01T00:01:00.000Z  es=100  ch=101  delta=+1
TOTAL                     es=200  ch=200  delta=+0
```

发现差异后，将时间范围缩小至异常分钟，分别改用 `1s` 和 `toStartOfSecond` 继续定位，再核对时间、IP、URL 和发送字节数。即使逐秒计数一致，仍可能存在一条重复写入、另一条遗漏的情况。

## 跨时间窗口的去重与均值

同一 IP 在第 29 秒请求仓库元数据，第 31 秒下载软件包。两次请求分属相邻的 30 秒窗口，各自的独立 IP 数均为 1。按分钟展示时，如果直接累加两个计数，结果就会翻倍。

物化视图将聚合状态写入 `access_log_30s`。以下查询展示状态的生成方式，仅保留时间和仓库两个分组维度。实际视图还按站点、状态码、请求方法、国家和 ASN 分组。

```sql
SELECT
    toStartOfInterval(event_time, INTERVAL 30 SECOND) AS bucket,
    repo,
    countState() AS pv,
    uniqCombined64State(client_ip) AS uv,
    sumState(body_bytes_sent) AS bytes,
    avgState(request_time) AS request_time_avg
FROM mirrorlog.access_log
WHERE event_time >= toDateTime('2026-07-31 22:00:00', 'UTC')
  AND event_time <  toDateTime('2026-08-01 00:00:00', 'UTC')
GROUP BY bucket, repo
```

查询时使用对应的 `Merge` 函数合并状态。以北京时间 12 月 1 日 06:00 至 08:00 为例，换算到 UTC 后，起点落在前一天。

```sql
SELECT
    repo,
    countMerge(pv) AS requests,
    uniqCombined64Merge(uv) AS ips,
    sumMerge(bytes) AS sent,
    round(avgMerge(request_time_avg), 3) AS avg_s
FROM mirrorlog.access_log_30s
WHERE event_time >= toDateTime('2026-07-31 22:00:00', 'UTC')
  AND event_time <  toDateTime('2026-08-01 00:00:00', 'UTC')
GROUP BY repo
ORDER BY sent DESC
LIMIT 10
```

`uniqCombined64Merge` 估算每个仓库的独立 IP 数。计算全站指标时，需要移除仓库维度，直接合并全部状态。同理，`avgMerge` 保留了不同窗口的请求量权重。

Vector 保持在线。选取已结束且避开实时写入的完整 24 小时窗口，分别查询明细表和聚合表。两侧均得到 **18,118,318 次请求**、2,000,851 个独立 IP（估算）、7,565,681,603,600 字节响应正文，平均请求耗时为 0.374069 秒。这组结果验证的是 ClickHouse 内部的聚合逻辑。

## 压缩策略的写入成本

同一批 200 万条日志包含 28 列，未压缩大小为 622.83 MiB。四组测试分别写入空表，保持数据和运行环境一致。

| 压缩方式 | 写入耗时 | 压缩后 |
| --- | ---: | ---: |
| LZ4 | 6.443 s | 174.35 MiB |
| ZSTD(3) | 8.727 s | 91.10 MiB |
| ZSTD(6) | 17.228 s | 81.78 MiB |
| 按列混用 ZSTD(3/6) | 15.827 s | 82.78 MiB |

按列混用 ZSTD(3/6) 比统一使用 ZSTD(3) 少占 8.32 MiB，写入耗时增加 7.1 秒。考虑持续写入的成本，最终选用表级 ZSTD(3)，时间列额外使用 DoubleDelta 编码。

## 从仓库统计追溯到文件

若仓库流量排名中 `debian-cd` 居首，需要回到明细表按 URL 汇总响应字节数。请求量排名容易受频繁更新的小型元数据文件影响，按字节数排序更适合定位带宽占用。

```sql
SELECT
    url,
    count() AS requests,
    sum(body_bytes_sent) AS sent
FROM mirrorlog.access_log
WHERE event_time >= toDateTime('2026-07-31 22:00:00', 'UTC')
  AND event_time <  toDateTime('2026-08-01 00:00:00', 'UTC')
  AND repo = 'debian-cd'
GROUP BY url
ORDER BY sent DESC
LIMIT 10
```

URL、IP 和 User-Agent 的取值数量很大，将它们全部纳入预聚合会显著增加分组数。因此，固定维度的统计使用聚合状态，支持任意地址和文件筛选的面板保留明细查询。后者的性能优化见[如何在镜像站里优雅地“点击房子”]({% post_url zh/2026-08-09-clickhouse-on-a-mirror %})。
