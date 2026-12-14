---
title: "Scheduling drift, leases and recovery in Synora"
date: 2026-10-24 16:54:24 +0800
lang: en
translation_id: synora-scheduling-leases
permalink: /2026/10/synora-scheduling-leases/
redirect_from:
  - /en/2026/10/synora-scheduling-leases/
featured: true
excerpt: "A 17-minute sync can shift a half-hour schedule. A late worker can overwrite a newer result. Synora handles the two failures separately."
description: "A 17-minute sync can shift a half-hour schedule. A late worker can overwrite a newer result. Synora handles the two failures separately."
tags: [Synora, Rust, rsync, Mirrors]
---

A repository starts syncing at 02:00 and finishes at 02:17. Starting a fresh 30-minute timer on completion moves the next run to 02:47. With the same duration again, the third run begins at 03:34, already 34 minutes behind schedule.

Synora separates the next scheduled instant from the authority to complete a run. The scheduler computes the former. The manager grants and checks the latter.

## Keep the original time anchor

An interval anchored at 02:00 always has slots at 02:00, 02:30 and 03:00. This Rust example reduces the [interval calculation](https://github.com/Palvef/synora/blob/5e8ec8f71cdd49ae4ab6336448960bda65c09bd4/crates/synora-core/src/schedule.rs#L143-L158) to whole seconds within one day.

```rust
fn next_slot(anchor: u64, period: u64, now: u64) -> u64 {
    assert!(period > 0 && now >= anchor);
    let elapsed = now - anchor;
    anchor + (elapsed / period + 1) * period
}

fn main() {
    let anchor = 2 * 3600;
    for minute in [17, 30, 41] {
        let next = next_slot(anchor, 1800, anchor + minute * 60);
        println!("{:02}:{:02}", next / 3600, next / 60 % 60);
    }
}
```

The output is `02:30`, `03:00` and `03:00`. The middle case matters. A request for the next slot at exactly 02:30 must return a strictly later instant to avoid enqueueing the current slot again.

This function only computes future slots. If the scheduler restarts at 02:41 with 02:30 still recorded as the next slot, the startup misfire policy determines what happens to the missed 02:30 run. The default `skip` advances to the next slot. The `run-immediately` policy attempts an immediate dispatch. Neither needs to move the anchor to 02:41.

## A successful run reports too late

Worker A finishes a transfer during a network interruption. Its completion message is delayed. The manager observes an expired lease and marks the run `LOST`. Once A has stopped writing and a new attempt has started, the delayed success message must leave that attempt intact.

The [completion handler](https://github.com/Palvef/synora/blob/5e8ec8f71cdd49ae4ab6336448960bda65c09bd4/crates/manager/src/router.rs#L787-L800) checks the caller, worker, token and attempt. Ownership can still change between reading a run and committing the result.

This simplified [storage update](https://github.com/Palvef/synora/blob/5e8ec8f71cdd49ae4ab6336448960bda65c09bd4/crates/db/src/store.rs#L891-L897) covers a successful remote run. Named parameters make the guards visible. The server supplies `:now`.

```sql
UPDATE job_runs
SET status = 'SUCCESS', finished_at = :now,
    lease_expires_at = NULL
WHERE id = :run_id
  AND worker_id = :worker_id
  AND retry_count = :attempt
  AND lease_token = :token
  AND lease_expires_at > :now
  AND status IN ('STARTING', 'SYNCING', 'RUNNING', 'CANCELLING');
```

An update affecting zero rows can indicate a different attempt, a stale token or a terminal run. The manager must stop before projecting a success onto the repository. Even if A claims both attempts, the attempt number and lease token distinguish them.

## What lease expiry can establish

A missing heartbeat means the manager can no longer confirm ownership. The old process may still have access to the shared directory. The database can reject its completion while the process continues to modify files.

Synora defaults to `on_worker_lost = "fail"`. Scheduled dispatch pauses after a lost run. Recovery starts by confirming that the original worker and any child container have stopped writing. Check the destination and last successful run before triggering a fresh sync. Automatic retries across hosts require a way to fence the previous writer.

## Two regression tests

The scheduling test varies completion time while preserving the original interval. The lease test submits an old completion after a different worker has claimed the run.

```bash
cargo test --locked -p synora-core drift
cargo test --locked -p manager completion_cannot_overwrite_a_new_claim_on_another_worker
```

The second test checks manager state. Shared-storage access during a cross-host takeover requires a separate test.
