---
title: "分布式镜像同步中的租约、调度漂移与故障恢复"
date: 2026-10-24 16:54:24 +0800
lang: zh
translation_id: synora-scheduling-leases
permalink: /zh/2026/10/synora-scheduling-leases/
featured: true
excerpt: "一个耗时 17 分钟的同步任务，下一轮应在 02:30 还是 02:47 启动？从 Synora 的调度算法追踪到过期 Worker 的结果提交。"
description: "一个耗时 17 分钟的同步任务，下一轮应在 02:30 还是 02:47 启动？从 Synora 的调度算法追踪到过期 Worker 的结果提交。"
tags: [Synora, Rust, rsync, Mirrors]
---

一个仓库要求每半小时同步一次。02:00 启动，02:17 完成。若在进程退出时重新计时，下一次启动就是 02:47。假设每轮耗时相近，到第三次启动时已经是 03:34，比原计划的 03:00 晚了 34 分钟。

Synora 把两个问题分开处理。调度器计算下一个计划时刻，Manager 决定当前哪一个 Worker 有权提交本轮结果。前者解决时间漂移，后者处理任务重试和网络中断。

## 用固定基准计算下一轮

固定周期任务保存一个时间基准。以 02:00 为起点，合法时刻始终落在 02:00、02:30、03:00 这条时间线上。以下 Rust 示例将一天内的时刻换成秒，只保留[周期计算](https://github.com/Palvef/synora/blob/5e8ec8f71cdd49ae4ab6336448960bda65c09bd4/crates/synora-core/src/schedule.rs#L143-L158)的整数部分。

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

输出依次为 `02:30`、`03:00`、`03:00`。第二项最容易写错。恰好在 02:30 求下一轮时，函数必须返回严格晚于当前时刻的值，否则刚处理过的时刻可能再次入队。

这个函数只计算未来的时刻。若调度器在 02:41 重启，且持久化的下次计划仍是 02:30，02:30 那一轮是否补跑，取决于启动时的错过调度处理策略。默认 `skip` 跳过已错过的时刻，`run-immediately` 则尝试立即派发。补跑一次也不需要把时间基准改成 02:41。

## 任务已结束，结果却来晚了

考虑一次网络中断。Worker A 已经完成同步，但结果上报仍在等待网络恢复。Manager 观察到租约过期，将任务标为 `LOST`。若已确认 A 停止写入并开始下一次尝试，A 迟到的成功消息就不能覆盖新状态。

[结果接口](https://github.com/Palvef/synora/blob/5e8ec8f71cdd49ae4ab6336448960bda65c09bd4/crates/manager/src/router.rs#L787-L800)核对调用方、Worker、令牌与执行轮次。仅在接口入口读取一次状态仍有竞争窗口。检查通过后、事务提交前，任务可能已经换了一次租约。

下面将[存储层更新](https://github.com/Palvef/synora/blob/5e8ec8f71cdd49ae4ab6336448960bda65c09bd4/crates/db/src/store.rs#L891-L897)简化为远程 Worker 提交成功的一种情况。命名参数便于看清条件，`:now` 由服务端取值。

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

检查受影响的行数很关键。更新 0 行可能意味着轮次已变化、令牌已失效，或任务已经结束。此时不能把消息当成本轮成功继续更新仓库状态。即使上一次和这一次都由 A 执行，Worker 名称相同也无法替代轮次和令牌校验。

## 租约过期后的写入边界

心跳中断只能说明 Manager 无法确认执行者仍然有效。旧进程可能还在下载，甚至仍能访问共享目录。数据库能拒绝它的结果，文件系统却不会读取这条 SQL。

因此，Synora 的 `on_worker_lost` 默认值为 `fail`。任务进入 LOST 后暂停后续定时派发。恢复时先核对原执行进程和容器是否退出，确认旧写入者已停止，再检查同步目录和上次成功记录，最后手动触发一轮同步。只有能够隔离旧写入者的环境才适合启用自动重试。

## 两个独立的回归用例

调度测试固定时间基准，改变每轮结束时刻，检查下一时刻仍落在原定周期上。租约测试则模拟任务被另一 Worker 领取，再提交旧 Worker 的完成消息，验证新任务状态没有被覆盖。

```bash
cargo test --locked -p synora-core drift
cargo test --locked -p manager completion_cannot_overwrite_a_new_claim_on_another_worker
```

第二项覆盖的是 Manager 的状态更新。验证跨主机接管仍需要独立检查共享目录的实际写入权限。
