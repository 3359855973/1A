---
id: "32eb2c06-e1b1-4c9e-abea-81d3f3ce8b33"
title: "解决 billion-context 与 dsh-live-compact 压缩引擎冲突（2026-12-16，desktop profile）"
description: "两个压缩引擎抢控制权的根因（已知冲突 #5984）、用户取舍、remove_bundle 卸载与三层验证；关联卸载流程文档 9e4069aa。"
status: "active"
created_at: "2026-12-16T08:49:37.407Z"
updated_at: "2026-12-16T08:49:37.407Z"
content_hash: "bd3199cbd1c84af3812814a566b8cef3c5991ef4017bd38a051af30accb5a17c"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-8913a34c-90b8-4b94-b016-2fc094c81856"
memory_body_ids:
  []
---

# 解决 billion-context 与 dsh-live-compact 压缩引擎冲突（2026-12-16，desktop profile）

## 用户诉求
用户给出 billion-context 诊断输出（compression conflict ledger：3 会话、11 条事件，全部 `third-party-plugin: dsh: dsh-live-compact`，来源 `C:\dsh-home\profiles\desktop\package.json`），问「如何解决这个冲突？」。

## 根因
- `C:\dsh-home\profiles\desktop\package.json` 同时依赖并 bundle 两个压缩引擎：`billion-context: 0.1.219`（line 17）与 `dsh-live-compact: 1.1.20`；两者都在 `dependencies` 与 `dsh.profile.bundles` 中启用。
- `C:\dsh-home\profiles\desktop\node_modules\billion-context\docs\configuration.md:2601` 明确把 `dsh-live-compact` 列为「已知冲突（#5984）」：它是竞争压缩引擎——自带 `cordis.patch.yml` 禁用 stock `compaction-basic` 行、注册自己的引擎行（`compaction-spine`/`dsh-live-compact`），preset 接管时把 preset 压缩行改名成自己；bili 的加载期压缩禁用 overlay（#3354）只认 stock 行名，对它结构不可见，其 checkpoint 落在 bili 视野之外。两个引擎对同一会话双重压缩会损坏 message refs。
- `configuration.md:2220`：`BILI_CONFLICT_SCAN` 默认开启，扫描 dsh profile dependencies 报冲突；横幅按 #3235 仅在 landed-unrecovered 证据时告警。
- 日志 `takeover gate refused ... no active initiator attribution (agentless/background...)` 是 bili 拒绝未归因的压缩调用，属正常拦截，非故障。
- 误判排除：`C:\dsh-home\profiles\desktop\node_modules\dsh-cost-meter\docs\billion-context-billing.md` 的「与 NodeJS 诊断共存 / captureFetch: false」讲的是另一处冲突（inspector 抓包 vs bili 的 globalThis.fetch accessor，#483），与本次压缩冲突无关，未改动。

## 危害判断
- `acp_status` 本会话 2 条 active 事件（2026-12-16 08:42:21Z、08:42:26Z），均指向 dsh-live-compact；诊断里的 11 条是跨会话累积。
- ledger 为 per-session，旧条目随旧会话清除；bili 有 rebase 自愈（#2432）。属应处理的风险，非已发生的事故。

## 用户决策与处置
- 提供三方案：A 卸载 live-compact（推荐，官方背书）；B 设 `SPINE_STAND_DOWN=1` 让位共存；C 只关横幅。用户经 ask_user_question 明确选 **A**。备选 B 的依据见 `C:\dsh-home\profiles\desktop\node_modules\dsh-live-compact\CHANGELOG.md:66-68`（1.1.15 起 `SPINE_STAND_DOWN=1` 让 bili 管新压缩、live-compact 只读恢复旧卡）。
- 执行：`tools.plugin_manager({ action: "remove_bundle", target: "dsh-live-compact" })` → `{stage:remove, changed:true, application:applied}`，pnpm 卸载 `dsh-live-compact 1.1.20` `exitCode:0`（pnpm 11.28.5）。
- warnings（与本次无关）：`serverName "tencent-docs"` / `"notion" already in use by another mcp-client instance`。
- 三处验证全过：`list_bundles` 无 live-compact；`package.json` 无 live-compact 匹配、`billion-context: 0.1.219`（line 17、66）仍在；`node_modules/dsh-live-compact` 无目录、无 `compaction-spine` 残留。
- 收尾要求：完全重启 DSH Desktop（仅刷新页面不够）+ 开新会话清 conflict ledger。
- 取舍已由父会话写入昔涟长期记忆（id `mem-mxpvzkdp-uande`）：只保留 billion-context，勿装回 live-compact。

## 复用要点 / 关联
- `remove_bundle` 的操作要点与验证方法另见 Document `9e4069aa-cfde-44eb-b14f-dbddd9bae3e5`「识别并卸载 dsh-plugin-subscriptions」：plugin_manager 返回 JSON 字符串须先解析；list_* 的 limit 上限 100；remove_bundle 的 target 用包名；三层验证 + 反向探测更可靠。
- 保留哪个压缩引擎属用户功能选择，处置前必须先问用户并得到明确答复，不擅自决定。
