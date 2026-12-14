---
title: "ClickHouse on a mirror · Optimizing repeated-download queries"
date: 2026-08-09
lang: en
translation_id: clickhouse-on-a-mirror
permalink: /2026/08/clickhouse-on-a-mirror/
redirect_from:
  - /en/2026/08/clickhouse-on-a-mirror/
description: "Candidate selection, exact URL counts, dual-stack subnet filters and repository share ratios in ClickHouse and Grafana."
featured: true
excerpt: "Selecting IPs before counting frequent URLs cut a 24-hour Grafana query from 65.88 s to 4.67 s. Which clients can this miss?"
tags: [ClickHouse, Grafana, SQL, Mirrors, HTTP]
---

A Grafana panel displaying just 50 client addresses took 65.88 seconds to query one day of mirror logs. Most of the work happened before sorting. Even an IP that fetched a single signing key had its own aggregate state for frequent URLs. Deferring that calculation until after candidate selection reduced the query time to 4.67 seconds.

The [access log migration]({% post_url en/2026-08-08-mirror-logs-es-to-clickhouse-en %}) covered the design of the 30-second aggregate table. Identifying repeated downloads requires both client addresses and complete URLs, so these queries use the raw `mirrorlog.access_log` table. The requests and addresses below are synthetic. Timings come from the original dashboard tests.

## URL frequency and partial downloads

The panel defines the repeat percentage as the share of requests from an address that target its most frequently requested URL.

Consider a 4 GiB file at `mirror.example.org/iso/dvd-1.iso`. The client at `192.0.2.7` makes eight requests. All return HTTP 206 and each transfers 512 MiB. This query reconstructs the sequence.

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

The repeat percentage is 100% and the total bytes equal the file size. Eight disjoint ranges and eight retries of the same range would both fit those observations. The `body_bytes_sent` field gives the length alone. Verifying overlap requires the request Range and response Content-Range headers.

The percentage is useful for selecting addresses for review. Blocking on this metric alone would penalize ordinary parallel downloads.

## Selecting candidates before computing popular URLs

A day of 18,981,586 requests produced 15,235,444 groups when aggregated by minute, IP and the dimensions required by the dashboard filters. About 80% of the original row count remained, and each group would also need its own URL state. That left little benefit in a separate aggregate table.

The revised plan ranks candidates using metrics such as request volume, then computes `approx_top_k` for the selected addresses. This example selects candidates by total request count and ranks them by estimated hits on the most frequent URL. Both stages use the same `hits` definition to keep the time, repository and host filters consistent.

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

The most frequent URL is `hot.1` and its estimated count is `hot.2`. The example returns `('/iso/dvd-1.iso',8,0)` and a share of 100%.

The dashboard defaults to at least 100 hits on the same URL. The lowest selectable threshold is 10. The example omits that filter to keep the eight requests visible. In the full query, `HAVING` filters candidates after aggregation. The shortlist limit is the larger of 100,000 and 100 times the display limit.

The two rankings can disagree. A client requesting 200 separate files ranks ahead of one fetching the same file 150 times in the first stage. The second client leads in the final ranking if both survive. When sorting by percentage, the first stage uses requests per estimated distinct URL as a proxy. Only the second stage computes the share of the most frequent URL.

This approach can miss addresses outside the shortlist. A fixed-window comparison with the full scan returned the same set of 50 leading IPs or prefixes. Sorting by percentage can still exclude low-volume clients with high repeat percentages.

## Verifying the count for one address

For an individual address, grouping by URL gives exact counts. The window function computes the denominator before the result is limited to ten rows.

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

Filtering on a single URL in the WHERE clause would restrict the denominator to that file and yield 100% every time. A file filter helps reconstruct the request sequence. The frequency calculation needs all URLs for the selected address.

## Dual-stack subnet filtering

The raw table stores both address families in an IPv6 column. For IPv4 /24 and IPv6 /64 groups, `cutIPv6` clears one trailing byte of a mapped address and eight of a native IPv6 address. The native IPv6 length comes first.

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

Clicking a prefix sets an equality filter on the matching precomputed prefix column in the Grafana view. Entering a CIDR manually invokes `mirror_ip_in_cidr` to test address membership. The extra 96 bits in a mapped IPv4 address turn `192.0.2.0/24` into `::ffff:192.0.2.0/120`. Native IPv6 networks such as `2001:db8:42::/64` retain their prefix lengths.

```sql
SELECT
    isIPAddressInRange('::ffff:192.0.2.7', '::ffff:192.0.2.0/120') AS inside,
    isIPAddressInRange('::ffff:198.51.100.7', '::ffff:192.0.2.0/120') AS outside
```

The results are 1 and 0 respectively. Drill-down links also preserve the repository, status and time filters so the detail rows remain comparable to the summary.

## Repository share ratios

The share ratio divides response bytes over the selected period by the current repository size. Since the logs and catalog update independently, the query aggregates bytes before joining the latest catalog records. Missing or zero sizes produce a NULL ratio.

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

A 100 GiB repository containing a 4 GiB DVD image reaches a 120% share ratio from 30 full transfers of that file alone. This metric measures cumulative distribution volume. It cannot identify how many clients downloaded an entire repository. Historical comparisons also depend on how much the repository size has changed.

## Dashboard measurements

The August 9, 2026 tests measured end-to-end times through the Grafana data source. Each query covered 24 hours. The record does not specify the sort key, threshold or whether the 30-second query cache was hit. The timings apply to that run.

| Panel | Before | After |
| --- | ---: | ---: |
| Repeated URLs | 65.88 s | 4.67 s |
| URL diversity | 38.81 s | 1.72 s |
| Traffic outliers | 39.62 s | 1.82 s |

Peak ClickHouse query memory for repeated URLs fell from about 64.5 GiB to 5–12 GiB. The other two panels replaced `topKIf` on country and city with `argMaxIf`. The fields now report the latest nonempty values in place of the most frequent ones. These can differ when a prefix spans several regions.
