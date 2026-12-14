---
title: "Indexing large DNS record sets during zone transfer"
date: 2026-12-12 21:24:43 +0800
lang: en
translation_id: dns-zone-validation
permalink: /2026/12/dns-zone-validation/
redirect_from:
  - /en/2026/12/dns-zone-validation/
featured: true
excerpt: "Validation of 4,096 A records at one name fell from 506.16 ms to 6.35 ms. The extra indexes also increased memory allocation."
description: "Validation of 4,096 A records at one name fell from 506.16 ms to 6.35 ms. The extra indexes also increased memory allocation."
tags: [DNS, AXFR, Go, Performance]
---

Validating 10,000 A records with distinct names took 5.65 ms. A smaller set of 4,096 records at one name took 506.16 ms in the same benchmark suite. The distribution of records across names explains the difference.

These measurements cover control-plane record validation after receipt. They exclude network transfer, database writes, DNSSEC signing and serving queries.

## The cost of a long chain

The original validator mapped each owner name to its last record and linked earlier records through an array of indices. A new record walked its own chain to check TTLs, duplicate data and alias conflicts.

For 4,096 valid records at one owner, a full walk visits `4096 × 4095 / 2 = 8,386,560` earlier entries. The same number of distinct names can require zero such visits. Allocating a nested index for every name would penalize that common case.

The revised implementation keeps short chains. When an owner reaches 16 records, it builds an index from the existing chain. The next record can use that index. The threshold is a local implementation choice.

## Views determine which records overlap

In this example, global means an unscoped record. The first two rows belong to independent named views.

```text
view     owner                TTL   type   value
east     pool.example.org.     60   A      192.0.2.10
west     pool.example.org.    300   A      192.0.2.11
global   pool.example.org.     60   A      192.0.2.12
```

The first two records may coexist. The third is visible to both views. Its TTL matches east but conflicts with west. Checking only the current view misses the conflict. Pooling every view together incorrectly rejects the second record.

A large owner therefore has a global index, an index for each named view and a union of the named views. Visibility determines which indexes to consult.

```go
func (p *transferOwnerIndex) conflicts(r *model.Record, covered uint16) bool {
    if p.global.conflicts(r, covered) {
        return true
    }
    if r.View == "" {
        return p.allNamed.conflicts(r, covered)
    }
    return p.named[r.View].conflicts(r, covered)
}
```

A named record checks the global index and its own view. A global record must also check the union. The union tracks mixed TTLs so one view cannot hide a conflict with another.

## Keep diagnostic behavior intact

Record type is part of the key. For RRSIG, the key also includes the covered type to separate signatures over A and AAAA. Within a set, the validator checks TTL, priority and content. Alias conflicts require checks across types.

When the index rules out a conflict, the validator adds the record directly. On a potential conflict it takes the original path to preserve error precedence and diagnostics. This accelerates large, valid transfers. It does not establish a linear worst-case bound for every input.

## Time and allocations

These historical measurements come from the 1.10.47 comparison on Linux amd64 with six logical cores. Both versions used the same benchmark code. Each figure is the median of three runs. The command runs in the control-plane module.

```bash
GOMAXPROCS=6 go test ./internal/store -run '^$' \
  -bench 'ValidateTransferredRecords10K|TransferredOwner' \
  -count=3 -benchtime=400ms -benchmem
```

| Sample | Before | After |
| --- | ---: | ---: |
| One name, 4,096 global | 506.16 ms | 6.35 ms |
| One name, 64 views, 4,096 records | 400.50 ms | 10.59 ms |
| 10,000 distinct names | 5.65 ms | 5.37 ms |

Bytes allocated per operation rose from 324,928 to 977,922 in the global case and from 324,928 to 1,608,501 with 64 views. These figures measure cumulative allocations per operation. Peak process memory requires a separate measurement. The distinct-name case stayed at 699,266 bytes in both runs.

## Compare decisions as well as timings

A fixed-seed differential test generates 120 sequences of 150 candidate records. The pairwise validator and the index evaluate each candidate. Only accepted records enter the next state, so the test can identify the first disagreement.

A separate case distributes 64 records at one name across four views, crossing the indexing threshold. It checks a new independent view, a duplicate, a global TTL conflict and a CNAME conflict. Acceptance cases expose unintended overlap between independent views.
