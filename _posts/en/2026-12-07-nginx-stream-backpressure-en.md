---
title: "Tracing a Redis timeout to NGINX Stream backpressure"
date: 2026-12-07 23:53:11 +0800
lang: en
translation_id: nginx-stream-backpressure
permalink: /2026/12/nginx-stream-backpressure/
redirect_from:
  - /en/2026/12/nginx-stream-backpressure/
featured: true
excerpt: "Redis had replied, but an NGINX worker was traversing rsync buffers. A byte-count callback separates quota checks from payload handling."
description: "Redis had replied, but an NGINX worker was traversing rsync buffers. A byte-count callback separates quota checks from payload handling."
tags: [NGINX, njs, rsync, Linux, Performance]
---

A series of Redis timeouts on a mirror raised a timing question. The response had reached the host, yet the NGINX worker responsible for the connection had not processed it.

The same process was forwarding rsync downloads. Samples from perf pointed to buffer-chain traversal in the Stream filter path. The two protocols shared time on the same event loop.

## Separating network time from callback delay

Three timestamps matter. The client sends the request, the reply reaches the host, and the application handles the response. The first interval includes network and server time. Process scheduling, event-loop work and other callbacks can extend the second.

A controlled test can isolate one part of that hypothesis. Run a slow Stream transfer and a small, fixed HTTP response on one worker. If the transfer monopolizes the worker, the unrelated HTTP probe will also wait. This test needs no Redis dependency.

That comparison measures responsiveness. Diagnosing the original incident still requires packet timing and sampled stacks. A timeout message alone cannot attribute a duration to buffer traversal.

## Where protocol parsing ends and metering begins

The [rsync queue]({% post_url en/2026-09-04-nginx-njs-rsync-queue-en %}) reads a protocol version and module name and handles the backend greeting. Once negotiation finishes, a quota decision needs the pending byte count and remaining allowance.

Passing each chunk into JavaScript prepares a payload buffer before the callback reads `data.length`. A slow client leaves output pending. Keeping the original buffers under proxy ownership allows downstream pressure to limit further upstream reads.

The [Stream patch](https://github.com/Palvef/hernet-pkgs/blob/a1f7aa096a668cac760da7968948382c7ae83a03/scripts/patch_njs_stream_guard.py#L40-L93) adds a synchronous `downstreamGuard` event to a custom build of njs. The following example requires that patch. It uses a 17-byte counter per session to demonstrate the interface. Shared per-IP accounting is separate.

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

JavaScript receives the length and final-buffer flag. A numeric return value must be an integer between zero and the chunk length. Returning `undefined` allows the entire chunk. The callback cannot send data or return a Promise. The C filter retains the original buffer, adjusts its end pointer to the permitted length and passes it downstream. This removes one payload copy into JavaScript. Other copies can still occur along the network path.

## When the allowance ends at a buffer boundary

For a 16-byte chunk followed by two bytes, only the first byte of the second chunk passes. When the allowance is shorter than the current buffer, the patch truncates the buffer, marks the final output and stops reading upstream. If the first chunk is exactly 17 bytes, the whole chunk passes. The next nonempty chunk receives an allowance of zero.

This Python model checks the byte boundary independently of socket closure and event scheduling.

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

A byte count alone would miss a filter returning the last byte of the second chunk instead of its first. Using distinct byte values also tests that the output is a contiguous prefix.

## Checking backpressure with a slow reader

The [regression test](https://github.com/Palvef/hernet-pkgs/blob/a1f7aa096a668cac760da7968948382c7ae83a03/tests/stream-guard.py#L26-L72) runs two Stream listeners and an HTTP endpoint on a single worker. The slow client reads up to 16 KiB at a time, then waits 2 ms. For eight seconds, an independent probe issues an HTTP request and waits 50 ms after each attempt.

The slow client must receive more than 1 MiB. Every HTTP probe must succeed and the longest must take less than 500 ms. A separate capped connection must return exactly 17 bytes. The test also checks for worker RSS below 64 MiB at the end of the run.

These numbers are acceptance thresholds. A final RSS sample cannot establish peak memory, and the single-worker check cannot predict production latency percentiles. It verifies transfer progress, quota accuracy and the responsiveness of unrelated connections together.
