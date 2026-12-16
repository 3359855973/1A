---
id: "9e4069aa-cfde-44eb-b14f-dbddd9bae3e5"
title: "识别并卸载侧栏「订阅」模块插件 dsh-plugin-subscriptions（2026-12-16）"
description: "从截图侧栏定位 provider、用 plugin_manager remove_bundle 卸载并多层验证；记录 plugin_manager 返回 JSON 字符串、分页上限 100、remove_bundle target 用包名等操作要点"
status: "active"
created_at: "2026-12-16T04:58:00.147Z"
updated_at: "2026-12-16T04:58:00.147Z"
content_hash: "003512ce235a10a0e10cfbe984ef390381ebc608b9696bd92414266d6c28e8ad"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-d214bd00-9347-4b63-8f9c-e6941dc49882"
memory_body_ids:
  []
---

# 识别并卸载侧栏「订阅」模块插件（2026-12-16，desktop profile）

## 用户诉求
用户截图（attachment sha256:f17a9dfb7677b89c74544892ce6c7af777a9e54c6901896afb882cd7ba1b6da8）中左侧栏有「订阅」入口，问由哪个插件提供，并要求卸载。

## 识别结论
提供者为 **`dsh-plugin-subscriptions`** v0.10.0（非官方插件，source `dsh-plugin-subscriptions@0.10.0`），安装位置 `C:\dsh-home\profiles\desktop\node_modules\dsh-plugin-subscriptions\`。
- 功能：把 ChatGPT(Codex)/Claude/Grok(X Premium)/GitHub Copilot/Google AI Ultra 订阅当作 DSH 的 LLM provider，带 OAuth 登录、侧栏「订阅」用量看板。
- 直接证据：`README.zh.md:12,41,45`（侧栏「订阅」→用量看板、左侧边栏入口开关）；`lib/client.js:733` `nav: "订阅"`，`:1019` `sidebarEntryHint`。
- 辨伪：README「相关插件」段提到审批策略/侧边栏图标由 `dsh-plugin-auto-review`、`dsh-sidebar-session-provider-icon` 提供——那指的是会话标题前的 provider 品牌 logo，不是「订阅」导航行，不能据此改判 provider。
- plugin-manager 条目：`entryId=include:llm-subscriptions`，`moduleName=dsh-plugin-subscriptions`，`patchId=llm-subscriptions`。
- 视觉侧 `vision_describe` 确认侧栏有「订阅」且无 provider 徽标；当时选中的是 DSH Mnemon，与本问题无关。

## 卸载执行
用官方通道，不手动删文件（AGENTS.md 硬盘规矩：清理一律进回收站、禁止直接永久删除）。
- `tools.plugin_manager({ action: "remove_bundle", target: "dsh-plugin-subscriptions" })`
- 返回 `{stage:remove, changed:true, application:applied}`；pnpm 卸载 `dsh-plugin-subscriptions@0.10.0` `exitCode:0`（pnpm 11.28.5，锁文件过供应链策略校验）。
- warnings 为既有的、无关的 mcp-client 冲突：`serverName "tencent-docs"` / `"notion" already in use by another mcp-client instance`——非卸载失败。
- `application:applied` 表示改动即时生效，无需重启。

## 验证结果（三层，全部通过）
1. `list_bundles`：total 由 72 → **71**，返回 71 条，nextOffset=null，subscription/llm-subscriptions 命中 **0**。
2. `list_plugins`：total 由 334 → **333**，翻页收集全部 333 条，dsh-plugin-subscriptions/include:llm-subscriptions/llm-subscriptions 命中 **0**。
3. 反向探测：二次 `remove_bundle` → `not-removable`；`set_bundle` → `cannot resolve profile bundle "dsh-plugin-subscriptions" ...`；`set_plugin include:llm-subscriptions` → `unknown-plugin`。
用户两次要求「重新检查一下删干净没有」，第二次复跑同一套验证结果一致。

## 工具要点 / 踩坑（可复用）
- `tools.plugin_manager` 返回的是 **JSON 字符串**，不是对象；必须先 `typeof x === "string" ? JSON.parse(x) : x` 才能读 `.entries`。早期 0 命中过滤是没解析导致的假象，不是插件不存在。
- `list_plugins` / `list_bundles` 的 `limit` 上限 **100**（超限报 `invalid arguments: offset must be a non-negative integer and limit must be an integer from 1 to 100`），靠 offset 翻页；结果键是 `entries`（不是 `bundles`）。
- `remove_bundle` 的 `target` 用**包名**（`dsh-plugin-subscriptions`），不是 entryId；无参会报 `target bundle name is required`。
- 验证插件是否真消失：重新解析 `list_*` 计数 + 用 `set_plugin`/`set_bundle` 反向探测是否报 unknown/not-removable，比单次列表更可靠。
- 上下文压缩：尝试压缩已被历史重写作废的旧 ref（如 m00015）会报 `Requested range(s) cannot be anchored ... are now recorded as DEAD`，只能用当前 acp_status 列出的 live ref，别盲信旧 ref 号。

## 关联
- `5ff7b541-e705-4663-8b06-f667f41acccc`：dsh-workbuddy-bridge 的 remove_bundle 卸载与验证——同为「plugin_manager 卸载 + 多层验证」流程，资源类型不同（locale namespace 冲突 vs 侧栏入口 provider）。

## 边界
本机处于 danger-full-access、审批提示已关闭（不得主动请求 sandbox 升级）；全程用官方 plugin_manager，未做任何手工文件删除。
