---
title: "Migrating mirror access logs from Elasticsearch to ClickHouse"
date: 2026-08-08
lang: en
translation_id: mirror-logs-es-to-clickhouse
permalink: /2026/08/mirror-logs-es-to-clickhouse/
redirect_from:
  - /en/2026/08/mirror-logs-es-to-clickhouse/
description: "PIT pagination, JSONEachRow inserts, per-minute reconciliation and validation of 30-second aggregate states for mirror access logs."
featured: true
excerpt: "A PIT cursor preserves timestamp ties during backfill. Minute-level counts expose differences that cancel in daily totals."
tags: [Elasticsearch, ClickHouse, Vector, Grafana, Mirrors]
---

Mirror access logs originally served URL lookups. As Grafana usage grew, the most frequent queries became traffic totals by repository, request counts by status code and distinct IP estimates across different time windows. These queries scan long periods but read relatively few columns.

Vector now parses the NGINX JSON logs and writes to `mirrorlog.access_log`. A Python backfill imports historical records from Elasticsearch. Two checks cover different stages of the migration. The first compares the raw records in ES and ClickHouse. The second compares ClickHouse aggregates against the raw table.

## Pagination at millisecond boundaries

The backfill divides UTC time into half-open intervals. If live ingestion begins at 01:00, the preceding batch covers `[00:00, 01:00)`. The raw table stores timestamps as `DateTime64(3, 'UTC')`, but several requests can still share a millisecond.

In this synthetic example the first two records end one page and the third begins the next.

```text
00:00:29.123  192.0.2.7    mirror.example.org  /linux/repodata/repomd.xml
00:00:29.123  2001:db8::8  mirror.example.org  /iso/dvd-1.iso
00:00:29.123  192.0.2.9    mirror.example.org  /linux/Packages/a.rpm
```

A strict timestamp comparison skips the third record. An inclusive comparison repeats the first two. The backfill opens a point in time (PIT), sorts on `@timestamp` and `_shard_doc`, then passes the entire final sort key to `search_after`.

This simplified loop covers a single interval. The authenticated ES client supplies `es_json`. The `insert` callback returns when the write succeeds. The example also checks for timeouts and shard failures before advancing the cursor.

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

Both the next request and the final cleanup use the latest PIT identifier. A cursor belongs to its PIT. After an interruption, check the destination before selecting the interval to replay.

## Field mapping and batch inserts

The historical `clientip` field maps to the ClickHouse `client_ip` column. This subset of the mapping converts IPv4 addresses to mapped IPv6 addresses and preserves native IPv6. Missing required values stop the batch so the source records can be checked.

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

Each line in a `JSONEachRow` batch is a separate JSON object. The caller supplies authentication headers and the endpoint. This example expects the default empty HTTP response on a successful insert.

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

Bind the endpoint and headers to `write_batch` before passing it to the pagination loop. Historical records without blocking-rule IDs receive the default empty `reasons` array. Rule-hit reports should start on the date collection of that field began.

The raw table uses plain `MergeTree`, daily partitions and an `event_time` sort key. The key permits duplicate rows. A response timeout can occur after a successful write, so an unconditional retry can duplicate an entire batch.

## Write timeouts at a page boundary

Suppose the first page ends at `00:00:29.123` and the client loses the insert response. Resuming after `max(event_time)` can omit the RPM on the next page. Restarting at the same timestamp can duplicate the first two rows. A cursor from a closed PIT cannot resolve this ambiguity.

Pause the affected backfill interval while live ingestion continues outside it. For the uncertain batch, compare source and destination counts grouped by millisecond, client address, method, host, URL, status and bytes, retaining the multiplicity of identical rows. The abbreviated mapping above omits the method, so include it in both projections for this check. Without a stable event ID, equal counts do not establish row identity.

For an unresolved difference, rebuild the entire closed interval in an isolated staging table and compare it with the source before planning a replacement. Reconcile the affected 30-second buckets separately. Replacing raw data parts does not replay inserts through the materialized view.

## Reconciling counts by minute

Elasticsearch uses a UTC `date_histogram`. ClickHouse uses matching bounds and bucket labels. Both queries below cover the same hour.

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

The comparison takes the union of minute keys and treats a missing bucket as zero. Iterating over the ES keys alone would miss any minutes present only in ClickHouse.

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

The opposing differences in this example cancel in the grand total.

```text
2026-08-01T00:00:00.000Z  es=100  ch=99   delta=-1
2026-08-01T00:01:00.000Z  es=100  ch=101  delta=+1
TOTAL                     es=200  ch=200  delta=+0
```

For each affected minute, switch the two queries to `1s` and `toStartOfSecond`, then compare timestamps, addresses, URLs and byte counts. Even per-second counts can conceal a duplicate paired with a missing record.

## Merging distinct counts and averages

A client fetches metadata at 29 seconds past the minute and a package at 31 seconds. Each 30-second bucket contains one distinct IP. Adding the two counts doubles the one-minute result.

A materialized view writes aggregate states to `access_log_30s`. The following example groups by time and repository. The full view also retains host, status, request method, country and ASN.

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

The corresponding `Merge` functions combine the states. This query covers 06:00–08:00 China Standard Time on December 1. In UTC the interval begins on the previous day.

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

`uniqCombined64Merge` estimates distinct addresses per repository. A site-wide estimate merges all states without grouping by repository. Similarly, `avgMerge` weights each interval by its request count.

Vector continued ingesting new requests. A completed 24-hour window outside the live write interval produced the same results from both tables. The totals were **18,118,318 requests**, an estimated 2,000,851 distinct IPs and 7,565,681,603,600 response body bytes. Mean request time was 0.374069 seconds. This comparison validates the ClickHouse aggregation step.

## Compression and write cost

The test used two million rows, 28 columns and 622.83 MiB of uncompressed data. Each run used the same input and environment and started with an empty table.

| Codec | Write time | On disk |
| --- | ---: | ---: |
| LZ4 | 6.443 s | 174.35 MiB |
| ZSTD(3) | 8.727 s | 91.10 MiB |
| ZSTD(6) | 17.228 s | 81.78 MiB |
| Per-column ZSTD(3/6) | 15.827 s | 82.78 MiB |

Per-column ZSTD(3/6) saved 8.32 MiB over ZSTD(3) at an additional write cost of 7.1 seconds. The final configuration uses ZSTD(3) as the table default and applies DoubleDelta to timestamps before compression.

## From repository totals to individual files

If `debian-cd` leads the traffic ranking, a second query groups raw records by URL. Ranking by bytes distinguishes bandwidth consumption from frequent requests for small metadata files.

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

Adding URL, IP and user agent to the aggregation key would produce a large number of groups. Fixed-dimension reports use aggregate states, while panels with arbitrary file and address filters query raw records. [ClickHouse on a mirror]({% post_url en/2026-08-09-clickhouse-on-a-mirror-en %}) covers the query plans for those panels.
