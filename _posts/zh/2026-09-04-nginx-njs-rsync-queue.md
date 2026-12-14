---
title: "使用 njs 实现 rsync 排队功能"
date: 2026-09-04 14:56:46 +0800
lang: zh
translation_id: nginx-njs-rsync-queue
permalink: /zh/2026/09/nginx-njs-rsync-queue/
tags: [NGINX, njs, rsync, Mirrors, Linux]
---

镜像站的 rsync 并发达到上限后，直接拒绝连接会让客户端自行重试。集中重试又会增加入口压力，且无法保证等待时间更长的客户端优先获得连接。

[njs 排队实现](https://github.com/Palvef/njs/blob/a3aec77d909a18a3d0ca14ee3f094cda29425cc5/nginx/examples/rsync/rsync.njs#L313-L328)在握手阶段分配票号，客户端在连接后端前就能收到排位信息。

## 让 `js_preread` 支持发包

按模块名选上游和排队都必须在真正连后端之前完成，也就是在 `js_preread` 阶段。但原生 `ngx_stream_js_module` 只允许在 `js_filter` 里调 `s.send()`，在 `preread` 里直接报错 `cannot send buffer in this handler`。

双方交换版本行后，客户端才提交模块名。为了在连接后端之前确定路由，代理在 `preread` 阶段发送 `@RSYNCD: 31.0\n`，并在排队期间通过 MOTD 行通知客户端当前排位。为支持这两次操作，补丁修改了 `nginx/ngx_stream_js_module.c` 中的发送逻辑。

- 在 `ngx_stream_js_ctx_t` 里加了 `preread` 和 `preread_send` 两个标记位；
- 在 `ngx_stream_js_preread_handler` 中标记 `ctx->preread = 1`；
- 在 `ngx_stream_js_ext_send` 和 `ngx_stream_qjs_ext_send` 里放行 `preread` 阶段向下游发数据（禁止向上游写），自动置 `flush = ctx->preread`，直接走 `ngx_stream_top_filter(s, cl, 1)` 刷出去；
- `ngx_stream_js_body_filter` 遇到 `ctx->preread_send` 直接透传给 `ngx_stream_next_filter`，避免重复进入后续 JavaScript 过滤逻辑。

## 握手、排队与透传

`rsync.njs` 的处理分两段：

在 `preread` 阶段，先过一遍独立的 `geo $rsync_forbidden` 表（只拦 rsync，不动 HTTP 策略，命中直接 `403` 结束）。通过后由 NGINX 主动发 `@RSYNCD: 31.0\n`，解析客户端发来的版本和模块名写进 `$rsync_module`，再按 `map` 查出对应的 `$rsync_backend`、`$rsync_max_active` 和 `$rsync_max_queued`。

所有队列状态存在 `rsync_queue` 里，多 worker、多监听端口共享同一套状态：

- `next:<backend>` 用 `dict.incr()` 拿递增票号，按到达顺序为同一上游的连接编号；
- `lock:<backend>` 用 `dict.add()` 做短租约互斥锁；
- `wait:<backend>:<ticket>` 和 `active:<backend>:<ticket>` 分别记等待和活跃槽位，默认租约 `rsync_queue_entry_ttl` 为 120 秒，正常连接会自动续租，防止 worker 异常退出留下死锁；
- 客户端在排队期间提前断连由 `monitorQueuedClient` 捕获立即清理；正常结束时通过 `njs.on('exit')` 和日志里求值 `$rsync_initial_queue_position` 立刻释放槽位。

公开示例（`a3aec77`）按上游严格执行 FIFO，只有队首连接能占用空闲槽位。

**后续扩展**在票据中加入客户端地址，允许配置单 IP 并发上限。此扩展未包含在下方链接的版本中。开启限制后，队列优先放行最早满足条件的连接。例如每个 IP 限制一个活跃连接，A1 正在传输，A2 和 B1 依次入队。上游出现空闲槽位时，B1 可以先连接，A2 保留原票号。

如果当前上游满载但队列没满，就定时轮询（默认 1 秒），入队时、排位或总人数变化时、以及每隔 60 秒都会往客户端写合法的 rsync MOTD 提示行。

连接取得槽位后，`s.done()` 将控制权交给 `proxy_pass`。上行过滤器保留 PROXY protocol v1/v2 头，按协商版本改写客户端的首行问候语，协议版本达到 30 时才追加 `.0`。下行过滤器移除后端重复发送的首行问候语，其余字节原样转发。

## 配置与日志

以下摘自公开示例，省略了后端选择和并发上限等 map 定义。完整配置见文末，四个消息变量均可单独调整。

```nginx
js_import rsync from '/etc/nginx/njs/rsync.njs';

js_set $rsync_initial_queue_position rsync.initialQueuePosition;
js_var $rsync_module '-';
js_var $rsync_queue_queued 'false';
js_var $rsync_queue_wait_seconds '0';
js_var $rsync_status_code '500';
js_var $rsync_queue_entry_ttl '120';

js_var $rsync_queue_busy_message 'Upstream {backend} has reached the maximum number of {max_active} connections. Your request is being queued.';
js_var $rsync_queue_status_message 'Your position: {position}, Total queued: {queued}';
js_var $rsync_queue_admitted_message 'Queue slot acquired after {wait_seconds} seconds. Connecting to the upstream.';
js_var $rsync_queue_full_message '@ERROR: Server queue is full for upstream {backend}; please retry later.';

js_shared_dict_zone zone=rsync_queue:1m type=number timeout=1d;

log_format rsync_example '$remote_addr module=$rsync_module '
                         'backend=$rsync_backend status=$rsync_log_status '
                         'queued=$rsync_queue_queued '
                         'initial_queue_position=$rsync_initial_queue_position '
                         'wait_seconds=$rsync_queue_wait_seconds';

server {
    listen 873;
    listen [::]:873;

    js_preread rsync.preread;
    js_filter rsync.filter;
    proxy_pass $rsync_backend;

    access_log /var/log/nginx/rsync.log rsync_example;
}
```

日志里会记下 `module`、`backend`、`status`（`200` 正常、`403` 黑名单、`429` 队列满或中途放弃、`500` 握手错误、`503` 票据过期或上游不可用）、`queued`、`initial_queue_position` 和 `wait_seconds`。注意 `access_log` 里要保留 `$rsync_initial_queue_position`，会话结束求值这个变量时会顺手清掉对应的队列票据和定时器。

[队列配置与脚本](https://github.com/Palvef/njs/tree/a3aec77d909a18a3d0ca14ee3f094cda29425cc5/nginx/examples/rsync) · [预读发送测试](https://github.com/Palvef/njs/blob/a3aec77d909a18a3d0ca14ee3f094cda29425cc5/nginx/t/stream_js_send.t) · [下载计量与背压]({% post_url zh/2026-12-07-nginx-stream-backpressure %})
