---
title: "Dual-stack iteration and cache isolation in a recursive DNS resolver"
date: 2026-12-04 01:20:23 +0800
lang: en
translation_id: dual-stack-dns-resolver
permalink: /2026/12/dual-stack-dns-resolver/
redirect_from:
  - /en/2026/12/dual-stack-dns-resolver/
featured: true
excerpt: "An AAAA lookup can reach a root over IPv6 and an authoritative server over IPv4. A referral shows where transport and cache scope diverge."
description: "An AAAA lookup can reach a root over IPv6 and an authoritative server over IPv4. A referral shows where transport and cache scope diverge."
tags: [DNS, Rust, IPv6, DNSSEC]
---

An AAAA query can reach a root server over IPv6 and then require an IPv4 address for the next nameserver. The requested record type and the address family used for transport are separate decisions.

The examples follow a Rust resolver with multiple outbound routes. The concurrency limit and routing behavior described here are implementation choices.

## Three slots in the first wave

A root hints file may list IPv4 addresses before IPv6. Taking the first three entries would keep IPv6 out of the first wave. The resolver rotates each family independently, allocates one slot to each and alternates the third. If one family runs short, the other fills the remaining slots.

This Python model orders synthetic addresses without sending queries.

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

Three limits concurrency per wave. Later waves can try additional candidates within the remaining time budget. A root exchange can use a system route for a different address family. Once a referral arrives, the original outbound binding applies again.

## A referral with only IPv6 glue

Suppose the authoritative leg is bound to IPv4. The parent returns the following referral, with TTLs omitted.

```text
QUESTION    www.child.example.org.  IN AAAA
AUTHORITY   child.example.org.      IN NS    ns.child.example.org.
ADDITIONAL  ns.child.example.org.   IN AAAA  2001:db8:10::53
```

The referral must advance toward the queried name. For an ordinary parent, the additional addresses must belong to the delegated child and match a named NS target. Here the AAAA passes the name checks but cannot be used over the IPv4 binding.

The resolver spends part of its remaining budget looking up an A record for `ns.child.example.org.`. If a cached result or another valid path yields `192.0.2.53`, the resolver can ask for the original AAAA over IPv4. If no path can supply a usable address, the query must terminate within its budget. Following the same referral indefinitely creates a loop.

A root referral needs a special case. A top-level domain can use nameservers under another top-level domain. This resolver accepts cross-TLD addresses from the root for explicitly named NS targets and ignores unrelated additional records.

## Cache scope for identical questions

Different providers can receive different CDN answers for one name. An explicit EDNS Client Subnet (ECS) can also affect the upstream choice. A key containing only the name and type would reuse a decision across routes.

This model includes the provider route, explicit ECS and the DNSSEC Checking Disabled (CD) bit. It assumes plain ASCII names and valid networks. The implementation also separates allowlist policies and explicit validation overrides.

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

The example normalizes the supplied request prefix. An absent ECS has its own key. This models local isolation only and omits the response scope returned by the upstream. Separating CD prevents data accepted without validation from reaching a client expecting validation.

## Refreshes need the same boundary

Background refreshes use both the cache scope and question key to identify work in progress. Later requests can subscribe to the same completion notification. Coalescing by name alone could make one route wait for an unrelated refresh on another.

A refresh that returns a CNAME without the target record must also complete the chain using the original client route. The resolver only updates the cache after completing that chain. Otherwise a refresh could replace a complete answer with a partial one.

Test the boundaries independently. Rotate a single-family prefix in the hints file and check that both families still appear in the first wave. Bind subsequent queries to IPv4 and test the A lookup with only IPv6 glue. Finally keep the question constant and vary the provider, ECS and CD flag one at a time to check for cache leakage.
