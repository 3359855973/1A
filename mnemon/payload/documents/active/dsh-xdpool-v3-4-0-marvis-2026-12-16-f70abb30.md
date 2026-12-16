---
id: "f70abb30-c7e1-49a5-8904-41f1ba68ecd3"
title: "dsh-xdpool v3.4.0 Marvis「风控校验」误报根因与升级路径（2026-12-16）"
description: "用户经 dsh-xdpool 调用腾讯 Marvis 模型时收到「请在官方客户端完成验证」；实为 v3.4.0 uskey 随机串被上游 4100404 拒收的误报，v3.4.1 已修；记录源码定位、PR #284 证据、本机客户端核查与升级注意事项"
status: "active"
created_at: "2026-12-16T05:37:00.839Z"
updated_at: "2026-12-16T05:37:00.839Z"
content_hash: "ef1f10ea49c51a841c759a626747caf606a147ca516b9fa6fb211d1a1744167b"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-aa3f41b9-f40d-402d-9032-f1564a6ed47b"
memory_body_ids:
  []
---

# dsh-xdpool v3.4.0 Marvis「风控校验」误报根因与升级路径（2026-12-16）

## 用户诉求与结论
用户报告在 DSH 中用 xdpool 插件调腾讯 Marvis 模型时弹出「腾讯 Marvis 触发风控校验，请在官方客户端完成验证后重试」，并追问「告诉我怎么完成验证？」与入口来源（m00154、m00157）。结论：**不是账号被风控，无需任何验证；这是 v3.4.0 的已知 bug，v3.4.1 已修**。检查点结束时已给出诊断，并提出可代为升级插件到 3.4.3，等用户点头。

## 源码证据（本机 C:/dsh-home/profiles/desktop/node_modules/dsh-xdpool，v3.4.0）
- 提示文案是插件硬编码，非上游原文：`lib/index.js:6681`: `if (code === 4100404) throw new MarvisError("腾讯 Marvis 触发风控校验，请在官方客户端完成验证后重试", 403);`；`lib/index.js:6680`: code 4100403 → 「登录态已过期…重新登录」401。
- `lib/index.js:6416` 注释：`MARVIS_UA = "AsyncOpenAI/Python 2.32.0"`，「The client identity the model gateway accepts. Anything else is answered `4100404`」。
- 上游 host `https://yybadaccess.3g.qq.com`，chat 端点 `/v1/chat/completions`，钱包 `/v3/marvis_get_wallet`，business id `marvis_client`；登录 QQ appId `1903794758`、微信 `wxb650708317d56f88`，OAuth 回调固定 `yybadaccess.3g.qq.com/marvis_client_login/marvis_oauth`。
- `lib/client.js:13383` `marvisErrorText`：401→登录失效、403→额度用完或账号受限；含中文的上游错误原样透传。
- 插件 403 注释：403 = 额度用完或账号在风控名单，宜换号而非重登；CHANGELOG #127 教训：重新登录不能解除风控标记。

## 根因（上游 PR #284，github.com/XDTrees/dsh-xdpool/pull/284）
腾讯自 2026-11-17 起校验 `Ual-Access-MarvisExt.uskey`，要求由 Beacon/Qimei SDK 按本次请求的七字段 busInfo（agentTag / conversationId / responseId / scene / model / nonce / originOpenID）现签。v3.4.0 发随机串，第一个请求即被拒 4100404，被插件误标成「风控校验」。重登、在客户端做验证都改不了这个结果。

## 修复版本
- v3.4.1（2026-12-13，PR #284）：uskey 每请求现签不缓存；SDK 只 require/init 一次但每次按当前账号 `setCommonParams({guid, login_openid, login_type})`；签不出就抛 `MarvisSignatureError` 在 fetch 前中止，绝不退回随机串；agentTag/scene/clientVersion/osVersion/clientPlatform 及 `Ual-Access-Requestid`、`Marvis-Model-Level` 等头对齐官方客户端；4100404/4100403 从不重试。同版还修好思考与正文粘连、工具调用、多模态看图与首行改写（4100406 才重试换票）。
- 最新 v3.4.3（2026-12-14）。本机 3.4.0 → 建议升 3.4.3。

## 签名组件与本机状态
- v3.4.1+ 不在插件包内分发腾讯闭源二进制：需先装一次官方 Marvis 客户端（仅 Windows），插件验 Authenticode 签名后把四个文件缓存到 `~/.dsh/marvis-native`（或 `MARVIS_NATIVE_DIR`），之后客户端可卸载。探测顺序：缓存目录→注册表 HKCU/HKLM/WOW6432Node Uninstall（DisplayName/键路径/InstallLocation/DisplayIcon 四路匹配，中文 DisplayName 可命中）→常见安装路径（ProgramFiles 三变体、LOCALAPPDATA、C~H 盘）→ magpie-marvis 本地目录。面板未就绪时给安装指引+缺失文件+「重新检测」。登录用 `randomUskeyPlaceholder` 不需真签名，仅 chat 请求需签名，故升级后大概率无需重登。
- 本机实测：注册表有 `Marvis` v1.60.38.11 与「腾讯应用宝移动应用引擎」5.10.81.10；`C:\Users\星玥-Alocasios\AppData\Local\Marvis` 下只有 `nmh` 目录和 5 个浏览器扩展 json（com.marvis.extension.360_se/360_speed/chrome/edge/qq_browser），递归未找到 win32-native 目录、beacon/qimei 的 .node/.dll 文件 → 客户端版本偏旧（插件期望 1.60.3300.x/1.60.3400.x），升级插件后面板若报缺文件，需更新 Marvis 客户端再点「重新检测」。

## 工具教训
- `web_fetch raw.githubusercontent.com` 被 SSRF 拦截（DNS 解析到 127.0.0.1）；改用 `mcp__github__list_releases` / `mcp__github__issue_read`，后者必须带 `method:"get"`。
- 对整个 node_modules 做 grep 会 120s 超时；先 `ls -d` 定位插件目录再在其中 grep。

## 相关文档
同会话另有文档 `9e4069aa-cfde-44eb-b14f-dbddd9bae3e5`「识别并卸载侧栏「订阅」模块插件 dsh-plugin-subscriptions（2026-12-16）」，记录同一 profile 的 plugin_manager 操作要点。
