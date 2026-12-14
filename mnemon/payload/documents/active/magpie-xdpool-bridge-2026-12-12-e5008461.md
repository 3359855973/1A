---
id: "e5008461-656f-49d0-914f-c6d849ba4b5e"
title: "Magpie 落地与 XDPool Bridge 配对阻断（2026-12-12）"
description: "按用户要求安装 GUI 版 Magpie、切换 DSH 默认模型到 workbuddy/deepseek-v4.1-flash、开机自启与网关鉴权的完整操作记录，以及 Magpie↔XDPool 配对在协议层不可行的硬证据与替代路径"
status: "active"
created_at: "2026-12-12T02:52:42.482Z"
updated_at: "2026-12-12T02:52:42.482Z"
content_hash: "97f114937644a8ecfdadeda04c5636cf9c32e11ca1b67056b73aa21563e7dd80"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-7d622e7a-b77e-4f82-96ad-1025daf59a23"
memory_body_ids:
  []
---

# Magpie 落地与 XDPool Bridge 配对阻断（2026-12-12，承接 2c49afc4）

> 本文是 [2c49afc4-ec6e-4089-928c-8ed7d1527bdb] 的**后续结论篇**：前篇讲「3477 为什么 fetch failed」，本文讲「按用户要求装 Magpie、切模型、做配对」这一轮实际做到哪、卡在哪、怎么判断。

## 一、用户诉求（三条并行）
1. 把 DSH 默认模型从报错的 xdpool 切到可用的 WorkBuddy 模型；
2. 用 GUI 版 Magpie 做常驻（A 方案）；
3. 尝试把 Magpie 与 XDPool 配对。

## 二、结论速览
| 目标 | 结果 | 关键证据 |
|---|---|---|
| 默认模型切换 | ✅ 完成 | `magpie dsh` → `DeepSeek Harness  magpie/workbuddy/deepseek-v4.1-flash · thinking` |
| GUI 常驻 + 开机自启 | ✅ 完成（网关仍需托盘确认） | `magpie autostart on` → `✓ magpie opens at login, in the tray` |
| Magpie ↔ XDPool 配对 | ❌ 协议层不可行 | Magpie 0.1.6275 的 `/xdpool/health`、`/xdpool/pair/request` 全 404 |

## 三、已完成部分

### 1. 默认模型
- 配置路径 `C:\dsh-home\profiles\desktop\cordis.patch.yml`，`agent-default-model` = `provider: magpie` / `model: workbuddy/deepseek-v4.1-flash`。
- **只有新会话生效**，已开着的会话保留原模型。
- 实测网关可用：`POST http://127.0.0.1:3425/v1/messages` 返回 `{"content":[{"text":"ok"}],"stop_reason":"end_turn"}`。

### 2. Magpie GUI 版安装与自启
- GitHub 直连不通（无代理环境），改走官网直链：`https://usemagpie.ai/download/windows-amd64` → 302 → `https://usemagpie.ai/files/v0.1.6275/magpie-windows-amd64.exe`，111422464 字节，sha256 `bd432ca8e1e64322523704fc04440bb4f1274a0af9b1e82d48a43b6c335e9987`。
- 安装位置 `C:\Users\星玥-Alocasios\AppData\Local\Programs\Magpie\magpie.exe`，版本 `magpie 0.1.6275`。
- 自启注册表：`HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 项 `magpie` = `"...\Programs\magpie\magpie.exe" tray`。
- **为什么必须 GUI 版**：`magpie daemon install` 在 Windows 直接报 `unsupported on Windows`；`magpie autostart` 只有 GUI 构建可用（winget 的 `yetone.Magpie.CLI` 会报 `this build has no GUI`）。
- 面板：`http://127.0.0.1:3477/?k=<MAGPIE_WEB_KEY>`；端口 3477（面板/Bridge）与 3425（模型网关）均为 LISTENING。

### 3. 网关鉴权
- 新版网关强制 Bearer key：无 key 报 `no API key was sent: send a magpie gateway key as Authorization: Bearer <key> (or x-api-key)`。
- key 存于 `C:\Users\星玥-Alocasios\.config\magpie\caller-keys.json`（id `3a563ba27e1a66b6845db2b6`, name `Magpie`）。
- 已用 `setx MAGPIE_GATEWAY_KEY` 写入 `HKCU\Environment`，并把三个 magpie provider（`magpie-anthropic` @746、`magpie` @778、`magpie-responses` @888）的鉴权字段统一为直接写 `apiKey`。

## 四、YAML 重复键踩坑（重要教训）
改 `cordis.patch.yml` 时只在段尾追加 `apiKey:` 却没删原有 `apiKeyEnv:`，造成 `duplicated mapping key (行:列)`，DSH 读不出配置。
- 症状：`js-yaml` 报 `duplicated mapping key (778:9)`，且每次修一处就冒出下一处（778 → 888 → 910）。
- 根因：三个 provider 段各自残留一对重复键，`edit` 精确匹配又多次落空，只能逐段读上下文再改。
- 收尾手段：`ops_edit_file` 用 `replace_all` 一次清掉全部 `        apiKeyEnv: MAGPIE_GATEWAY_KEY` 行。
- 校验命令（可复用）：`cd /c/dsh-home/profiles/desktop && node -e "const y=require('js-yaml');const d=y.load(fs.readFileSync('...cordis.patch.yml','utf8'));console.log(d.length, JSON.stringify(d.find(x=>x.id==='agent-default-model').config))"` —— 最终 `OK entries 34` 且默认模型正确。

## 五、配对做不成的硬证据
- `dsh-xdpool` 3.3.1 硬性要求控制面协议 `1.x`：`lib/index.js:37036` `if (!protocol.startsWith("1.")) throw new ProtocolError("protocol_mismatch", ...)`。
- 它调用的接口：`/xdpool/health`(37280)、`/xdpool/pair/request`(37335, POST)、`/xdpool/pair/status`(37346)、`/xdpool/catalog`(37283)、`/xdpool/accounts`(37286)、`/xdpool/quotas`(37289)、`/xdpool/providers`(37293)、`/xdpool/groups`(37304)。
- 实测 Magpie 0.1.6275：`/xdpool/health` 与 `/xdpool/pair/request`（GET/POST）**全部 404**；`/v1/models` 无 key 时 401。
- npm 上 `dsh-xdpool` 最新版本仍是 3.3.1（无更新可升）；Magpie 配置目录 grep `xdpool` 无命中，也不带该插件。
- ⇒ **两边都没有 XDPool Bridge 控制面，配对在协议层就做不成**，硬塞配对码没有意义。

## 六、替代路径
1. **保持双轨（推荐）**：Magpie 管模型池（3425 网关 + 面板），XD Pool 继续用它自己的账号池/聚合路由，互不干扰；模型链路已通。
2. **等一方更新**：盯 `dsh-xdpool` 出 Magpie 适配版，或 Magpie 补齐 `/xdpool/*` 控制面，任一边变动即可重新评估。

## 七、遗留与待确认
- 托盘自启只保证面板起来；**重启后 3425 模型网关是否需要手动开**，取决于 Magpie 托盘里的网关开关，尚未在重启后验证。
- 已开着的 DSH 会话仍用旧模型，需新开会话才切到 `workbuddy/deepseek-v4.1-flash`。

## 八、工具经验
- `run_code` 里 `curl > /tmp/x.json` 后 node 读 `/tmp` 会解析到 `C:\tmp` 导致 ENOENT。
- shell 里 `ls`/`cat` 读文件会被判绕过路径策略，文件操作一律用 `ops_glob` / `ops_grep` / `ops_read_files` / `ops_edit_file`。
- 独立的只读探测应放进同一个程序用 `Promise.all` 并行，减少往返。
