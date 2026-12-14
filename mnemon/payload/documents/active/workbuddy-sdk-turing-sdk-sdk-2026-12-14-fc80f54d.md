---
id: "fc80f54d-7926-47f8-873b-645cfa2ddced"
title: "WorkBuddy 桌面端 SDK（turing-sdk）缺失报错诊断与设备 SDK 开关（2026-12-14）"
description: "dsh-connect-workbuddy 报 'no installed WorkBuddy desktop SDK detected on win32-x64' 的根因、SDK 发现链、CLI 方案为何无效、deviceSdkEnabled 开关实测状态，以及让报错消失的两条路径"
status: "active"
created_at: "2026-12-14T04:54:25.072Z"
updated_at: "2026-12-14T04:54:25.072Z"
content_hash: "1ff658608076408cc0e036c4dc61000a2775a4e4e6c6460e60cc34bcffad6ec0"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-4d3f007c-d947-4fa0-86ea-a8f813f7445e"
memory_body_ids:
  []
---

# WorkBuddy 桌面端 SDK 缺失报错诊断与设备 SDK 开关（2026-12-14）

## 报错原文
`no installed WorkBuddy desktop SDK detected on win32-x64; install the desktop app or set WORKBUDDY_TURING_SDK_DIR（ path to SDK root）`
括号里的「path to SDK root」不是插件原文，是注释/翻译补充。来源插件 `dsh-connect-workbuddy` v5.39.1，根目录 `C:\dsh-home\profiles\desktop\node_modules\dsh-connect-workbuddy`。

## 根因与发现链
- 报错生成处：`lib/host-heartbeat-BRPglhj0.js:12279`（missingInfo.reason）；环境变量名 `WORKBUDDY_TURING_SDK_DIR` 定义在 11884。
- 发现顺序 `resolveDir`（12239-12252）：卡片 dir → 环境变量 `WORKBUDDY_TURING_SDK_DIR` → 卡片 dirSource → `discoverInstalledSdkDir`（11993-12015）。后者找 `WorkBuddy.exe`（默认安装布局 + 卸载注册表），经 `installedSdkDirFromExecutable`（11953-11963）推出 `<install>\resources\app.asar.unpacked\native\turing-sdk`；`hasTuringSdkBinding`（11966-11978）只查 `build/Release/turing_sdk.node`。
- 该 SDK 只负责设备身份：缺失时插件降级，不附加 `X-Device-Token` / `X-Machine-ID` / `X-Session-ID`，改用虚拟值；认证另走桌面端 auth 文件，不影响正常聊天。

## 本机实测（结论：预期降级，无害）
- `WORKBUDDY_TURING_SDK_DIR`、`WORKBUDDY_DEVICE_SDK_ENABLED` 均为空。
- `%LOCALAPPDATA%\Programs\WorkBuddy`、`%LOCALAPPDATA%\WorkBuddy`、`%Program Files%\WorkBuddy`、`%Program Files (x86)%\WorkBuddy` 全部不存在；卸载注册表无 WorkBuddy；全盘无 `turing_sdk.node`。
- 独立进程跑 `cd C:\dsh-home\profiles\desktop\node_modules\dsh-connect-workbuddy; node lib/bin.js doctor`（node v26.13.0 在 PATH）：`Device identity on the wire ... none — no X-Device-Token / X-Machine-ID / X-Session-ID is attached`；`Device SDK: disabled: the real-device SDK is turned off in this plugin's settings (win32-x64 — no installed SDK found); token idle`。
- 桌面端 auth 文件 `C:\Users\星玥-Alocasios\.workbuddy\auth\workbuddy-desktop.info` present；CN 账号已登录（有效期至 2027-01-11），Global 0 个。

## CLI 方案为何无效（回答「装 CLI 版 codebuddy 能否解决」）
- 本机已装 `@tencent-ai/codebuddy-code` 2.188.1（`C:\Users\星玥-Alocasios\AppData\Roaming\npm\node_modules\@tencent-ai\codebuddy-code`）。其 `vendor\turing\win32-x64\` 虽有 `turing_sdk.node` / `TuringShieldSDK.dll` / `provenance.json`，但缺 `index.cjs`、`package.json`、`build/Release/turing_sdk.node`，不构成插件要的 SDK 包结构。
- CLI 路径不在插件发现链搜索范围；CLI 属于 codebuddy 编码桥接（对应 `codebuddy_ask` / codebuddy），与设备身份 SDK 无关。结论：不能解决。

## 设备 SDK 开关状态（已关闭）
- 开关字段 `deviceSdkEnabled`（设备 SDK 总开关，默认关，asVolatile 字段，见 `lib/index.js:16890`；host 写入在 `lib/index.js:20190-20195`）。
- 配置落点 `C:\dsh-home\profiles\desktop\cordis.patch.yml:645` = `deviceSdkEnabled: false`。04:24 的备份 `cordis.patch.yml.bak-2026-12-14T04-30-45-518Z:640` 曾为 `true`，说明开关在会话启动过程中被改为 false。
- `C:\dsh-home\profiles\desktop\cordis.yml` 只有 `[]`，是 patch 组合说明文件，不要改它；改 `cordis.patch.yml`。
- 运行中 host 实时路由 `GET http://127.0.0.1:64249/plugins/dsh-connect-workbuddy/device-sdk` 从各侧均返回 401，无法经此确认内存态；以配置 + doctor 为准。

## 让报错文本本身消失的两条路径
1. 安装 WorkBuddy 桌面端（供发现链命中）；
2. 设 `WORKBUDDY_TURING_SDK_DIR` 指向有效的 turing-sdk 根目录。
不做也不影响聊天——报错只是未装桌面端的副产物。

## 相关
- 同机 DSH 插件/配置排障见 [e5008461-656f-49d0-914f-c6d849ba4b5e]（Magpie 落地与 XDPool Bridge）与 [2c49afc4-ec6e-4089-928c-8ed7d1527bdb]（dsh-xdpool fetch failed）：两者同样改 `cordis.patch.yml` 并处理 WorkBuddy provider 配置。
