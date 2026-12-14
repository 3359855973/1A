---
id: "2c49afc4-ec6e-4089-928c-8ed7d1527bdb"
title: "dsh-xdpool「无法连接到 XDPool Bridge（3477）：fetch failed」根因与修复（2026-12-12）"
description: "Magpie 模式插件报 ECONNREFUSED 3477 的完整证据链、插件源码精确定位、Magpie 安装与配对步骤、以及切回 Local 模式的回退路径"
status: "active"
created_at: "2026-12-12T01:52:15.642Z"
updated_at: "2026-12-12T01:52:15.642Z"
content_hash: "1f84e818398e9868247bbb0b49e5a55533531ada689fdc44c54a383ca1a9fd5b"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-0ed2e599-98c1-4b59-8f6b-fc74497e7f01"
memory_body_ids:
  []
---

# dsh-xdpool "无法连接到 XDPool Bridge（http://127.0.0.1:3477）：fetch failed" 诊断与修复（2026-12-12）

## 现象
DSH 桌面端（GUI http://127.0.0.1:53303，checkout `C:\dsh\resources\app.asar\dsh\`）报：
`无法连接到 XDPool Bridge（http://127.0.0.1:3477）：fetch failed`

## 结论
本机 3477 端口没有任何进程监听，请求被系统直接拒绝；不是代理、不是防火墙、不是网络故障。

## 证据链（实测）
- `TypeError: fetch failed`，cause = `Error: connect ECONNREFUSED 127.0.0.1:3477`，code `ECONNREFUSED`，errno `-4078`，syscall `connect`。
- `netstat -ano | findstr :3477` → 无监听；`tasklist` 查 magpie → 无进程；两次复测结果一致。
- `HTTP_PROXY/HTTPS_PROXY/ALL_PROXY/NO_PROXY` 全空，排除代理干扰。
- `C:\dsh-home\.xdpool\magpie-pairing.json` 不存在（`ops_stat` 返回 `exists: false`，从未配对）。
- 报错原文来自插件：`dsh-xdpool/lib/index.js:38257`
  `reason: \`无法连接到 XDPool Bridge（${controlUrl}）：${error instanceof Error ? error.message : String(error)}\``
- 默认控制面地址：`lib/index.js:36979` `const MAGPIE_CONTROL_DEFAULT = "http://127.0.0.1:3477";`；配置项 `magpieControlUrl` 默认同值（`lib/bin.js:14380`、`lib/index.js:44764`，描述 "XDPool Bridge control URL for Magpie mode"）。
- 未配对分支：`lib/index.js:38247` "尚未完成与 XDPool Bridge 的配对，请先在 XDPool Bridge 完成配对后再切换。"
- 只允许回环：`lib/index.js:37027` `if (!isLoopbackUrl(base)) throw new ProtocolError("protocol_mismatch", "XDPool Bridge 只允许本机回环地址");`
- 客户端：`lib/index.js:37221` 注释 "HTTP client for the XDPool Bridge control plane."，`MagpieControlClient` 默认 `timeoutMs = 6e3`，失败抛 `MagpieControlError("magpie_offline", ...)`（`lib/index.js:37258-37259`）。

## 架构关系
`dsh-xdpool` v3.3.1（作者 XDTrees，MIT）自 3.3.0 起提供 **Magpie 模式**（CHANGELOG：`**magpie:** Magpie mode + unified quota center on 3.2.0, with per-unit credit isolation`），需要本机运行 yetone 的开源本地网关 **Magpie**（https://usemagpie.ai/）：
- Magpie **Gateway**：默认 `127.0.0.1:3425`（OpenAI / Anthropic / Gemini 互转）。
- **XDPool Bridge 控制面**：默认 `http://127.0.0.1:3477`（配对、额度、账号、模型目录）。

插件设计上**不降级**：`lib/client.js:21115` 界面原话「无法连接到 Magpie 控制面或 Gateway。DSH 不会静默回退到本地 Node；请确认 Magpie 正在运行，恢复后此面板会自动刷新。」因此 Magpie 停摆即整条模型链路断。

相关配置（`C:\dsh-home\profiles\desktop\cordis.patch.yml`）：
- 第 4-8 行 `agent-default-model` → `provider: xdpool`，`model: deepseek-v4.1-flash`
- 第 34-35 行 `- id: llm-xdpool / name: dsh-xdpool`（插件注册）
- 第 1063-1066 行 `taskAgentModel` → `provider: xdpool`，`model: hy4flash-free`
- 第 1188 行 `dsh-help-me-to-ask` → `brainProvider: xdpool-global-vision`
- `profiles/desktop/package.json` `"dsh-xdpool": "3.3.1"`，bundles 列表第 87 行含 `dsh-xdpool`
- `magpieMode` 在配置文件中没有显式项（默认 false，见 `lib/index.js:44763` `z.boolean().default(false)`），即当前仍是 Local 模式
- `C:\dsh-home\.xdpool\startup.log` 最后一条启动记录为 2026-12-12T01:20:59.963Z，只有 local shim（cn=http://127.0.0.1:53304, global=http://127.0.0.1:53305），无 Magpie 相关条目

## 修复路径
### A. 装 Magpie 并配对（用上 Magpie 模式）
1. 从 https://usemagpie.ai/ 下载 Windows 桌面版（GitHub release：`magpie-windows-amd64.exe`，ARM 为 `magpie-windows-arm64.exe`；纯终端版 `magpie-cli-windows-amd64.exe`）。**注意**：`winget` 里 `newdee.Magpie` 是同名的另一个本地搜索工具（dfine 出品），不要装错；`yetone.Magpie.CLI`（v0.1.6184）才是 magpie 的终端构建，安装类型为 portable。
2. 启动后确认 3477 有监听：`netstat -ano | findstr :3477`。
3. 配对二选一：
   - 插件面板 → 「打开 XDPool Bridge」（`lib/client.js:21020-21030`，`href=bridgeUrl`）→ 发起配对取 6 位码 → 点「检查配对结果」（`lib/client.js:21341-21353`："请打开 XDPool Bridge（...），输入上方 6 位配对码并批准，再点击「检查配对结果」。"）；
   - CLI：`dsh plugin --profile desktop exec dsh-xdpool magpie-pair`（可加 `--url`，`lib/bin.js:14990` `commandMagpiePair`），窗口 5 分钟（`deadline = Date.now() + 3e5`），成功写 `~/.dsh/.xdpool/magpie-pairing.json`（`lib/bin.js:15009`）；失败提示 "配对被拒绝/已过期，请重新运行 magpie-pair。"（`lib/bin.js:15013`）。
   - 状态检查：`magpie-status`（`lib/bin.js:14967` `commandMagpieStatus`，输出 `Gateway 在线/离线`，`return health.gateway.online ? 0 : 1;`）。
4. 配对成功后才允许切 Magpie 模式（`lib/index.js:38314-38332`：切换前先 `defaultProbeMagpie`，未 online 返回 `magpie_offline`、未 paired 返回 `not_paired`，两者都拒绝切换并保留 Local）。

### B. 切回 Local 模式（不装 Magpie）
面板右上角模式切换 `Magpie 模式 | Local 模式`（`lib/client.js:20973-20996`），点 Local 并确认即可；`lib/client.js:21056` 明确「切换后模型请求将恢复走本地 XDPool；Magpie 配对信息、账号池、渠道与自动化配置均完整保留，不会关闭 Magpie 程序」。若本就在 Local 模式（本机现状），「Magpie 当前离线 / 未连接」只是状态提示，不影响正常使用。

## 边界
- 修复需要本机安装 Magpie、登录供应商、在网页输入配对码，属需要用户授权的 GUI/账号操作，助手不能代为完成。
- 本机 `C:\Users\*\AppData\Local\Programs` 下无 Magpie 痕迹，注册表 Uninstall 项也无命中，即 Magpie 从未安装。
- 无需修改 `cordis.patch.yml`：恢复路径就是 A 或 B 二选一。

## 证据来源文件
- `C:\dsh-home\profiles\desktop\node_modules\dsh-xdpool\lib\index.js`（36979、37027、37221-37260、37647-37684、38233-38332）
- `C:\dsh-home\profiles\desktop\node_modules\dsh-xdpool\lib\bin.js`（13906-13911 `xdpoolDataDir()` / `magpiePairingPath()`、14380、14967-15019）
- `C:\dsh-home\profiles\desktop\node_modules\dsh-xdpool\lib\client.js`（20234-20236、20809、21020-21115、21319-21357）
- `C:\dsh-home\profiles\desktop\cordis.patch.yml`、`C:\dsh-home\.xdpool\startup.log`、`C:\dsh-home\profiles\desktop\package.json`

参考：dsh-xdpool README / CHANGELOG（GitHub XDTrees/dsh-xdpool，npm `dsh-xdpool`）；magpie 文档 https://usemagpie.ai/docs/zh/start 。

Related documents: 59d61c9a-e047-47b1-a815-99f44ecfc774（乱码总谱；仅作为"报错文本→根因定位"方法参照）。
