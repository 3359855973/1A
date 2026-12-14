---
id: "93666bb8-b963-47e0-abeb-70415e35404e"
title: "dsh-image-gen 自动更新失败致插件缺失：重复 webserver 路由与重启恢复（2026-12-06）"
description: "dsh-market 后台自动更新 0.12.39→0.12.40 触发 /dsh-image-gen/design/export 重复路由、回滚失败的日志证据、文件完好性核查与重启恢复步骤"
status: "active"
created_at: "2026-12-06T08:21:58.257Z"
updated_at: "2026-12-06T08:21:58.257Z"
content_hash: "b4fc27a29ba15a7d6d9dc4e0258b37bd3715fff825990813a7b0caab58a034bb"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-a16ec2b9-fb2a-49bf-8647-d9370438c27c"
memory_body_ids:
  []
---

# dsh-image-gen 自动更新失败导致插件缺失：重复 webserver 路由（2026-12-06，desktop profile）

## 现象
用户收到启动告警：
`dsh: warning: 1 entry did not activate dsh-image-gen (@goodandready/dsh-image-gen): Error: webserver: duplicate exact route "/dsh-image-gen/design/export"`
本次会话里该插件不可用，旧版本也没能装回。

## 根因
- dsh-market 后台更新检查（每 12 小时一次，state.json 中 backgroundUpdateChecks=true、backgroundUpdateIntervalHours=12）把 `@goodandready/dsh-image-gen` 从 0.12.39 推到 0.12.40。
- 0.12.40 激活时要注册 webserver 路由 `/dsh-image-gen/design/export`，但同一进程里 0.12.39 的旧实例还占着这条路由 → duplicate exact route → 新版本起不来。
- 市场尝试回滚到 0.12.39，但同一运行进程 Cordis 路由表已乱，回滚同样失败，插件处于“缺失”状态。
- 0.12.40 另有兼容性告警：市场 install-compat 记录 `@deepseek-ai/dsh-atomic-write@>=0.2.2-rc.5 <0.3.0-0 vs 0.2.0-rc.2` 版本不符。

## 关键证据（路径与原文）
- `C:/dsh-home/profiles/desktop/.dsh-market/log.ndjson` 中 image-gen 相关末段：
  - `{"at":"2026-12-06T08:15:43.368Z","event":"update-start","detail":"@goodandready/dsh-image-gen -> @goodandready/dsh-image-gen@0.12.40 (profile desktop)"}`
  - `{"at":"2026-12-06T08:16:50.155Z","event":"update-in-place","detail":"@goodandready/dsh-image-gen: the host answered at step install: failed (operation-error); restore failed"}`
  - `{"at":"2026-12-06T08:16:50.167Z","event":"update","detail":"@goodandready/dsh-image-gen -> ... exit=1 err=… / The old version could not be put back either, so the plugin is missing right now. Reopen DSH and the market will reinstall 0.12.39, or reinstall it from Settings → Plugins now."}`
- `C:/dsh-home/profiles/desktop/.dsh-market/pending-updates.json`：一条 `from: 0.12.39, to: 0.12.39, step: "removing", startedAt: 2026-12-06T08:16:50.156Z` 的卡住记录。
- 磁盘上 0.12.39 完好：`C:/dsh-home/profiles/desktop/node_modules/@goodandready/dsh-image-gen/package.json` version=0.12.39；`C:/dsh-home/profiles/desktop/package.json` 第 5 行声明 `"@goodandready/dsh-image-gen": "0.12.39"`；`pnpm-lock.yaml` importers/packages/snapshots 三处均为 0.12.39；`cordis.patch.yml` 1139-1142 行仍配置 `- id: dsh-image-gen / name: @goodandready/dsh-image-gen / config: provider: seedream`；`.dsh-market/state.json` 该插件仍在「功能性」组启用列表、未在 disabled 中。
- 结论：文件没丢，只是没被 Cordis 加载，卡住的是运行时路由表 + pending-updates 记录。

## 恢复办法
- 最干净：完整重启 DSH。重启清空 Cordis 内存路由表，宿主按配置重新加载 0.12.39；市场日志也说明下次启动会把这次卡住的移除「完成或撤销」。重启后到 设置 → 插件 确认 dsh-image-gen 为 0.12.39 且启用。
- 备选：现在从 设置 → 插件 重装也行，但当前进程旧路由未清，可能再撞一次，不如重启利索。
- 运行时路由冲突无法在会话内热修，只能靠重启清。

## 防复发（需用户确认，本次未改）
- 0.12.40 同时带重复路由与依赖兼容告警，暂不适合自动升。
- 可选：关闭 dsh-market 的 backgroundUpdateChecks，或把版本钉死在 0.12.39；但前者影响所有插件的自动更新，副作用需先跟用户确认。本次会话未擅自改配置。

## 关联
- 同机 dsh-ima tarball 直链修复文档（id 5445cdfb-6614-4d1b-90b8-fa9ca1b8a545）：同为 desktop profile 依赖/包管理故障，但根因不同（npmjs 下架 vs 运行时路由冲突）。
