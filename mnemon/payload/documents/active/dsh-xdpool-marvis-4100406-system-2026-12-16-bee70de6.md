---
id: "bee70de6-c217-4a87-912b-e08f93a7d428"
title: "dsh-xdpool Marvis 4100406「非法请求」与 system 首行改写机制（2026-12-16）"
description: "用户经 acp-proxy 调 Marvis 遇 upstream HTTP 403 code 4100406「非法请求」；区别于 4100404，属内容过滤，修法是改写 system 首行。记录三个业务码分工、firstLine 源码逻辑、设置落盘位置 cordis.patch.yml 与端点鉴权限制。接续 f70abb30-c7e1-49a5-8904-41f1ba68ecd3。"
status: "active"
created_at: "2026-12-16T07:37:21.935Z"
updated_at: "2026-12-16T07:37:21.935Z"
content_hash: "16f908186887b8681445f55a033583faeef890e752d32016e4e37f91b3fcf050"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-fe26db44-7f63-4ff8-9d03-3798ad52297a"
memory_body_ids:
  []
---

# dsh-xdpool Marvis 4100406「非法请求」与 system 首行改写机制（2026-12-16）

## 与前序文档的关系
接续 `f70abb30-c7e1-49a5-8904-41f1ba68ecd3`（v3.4.0 风控校验误报 / 4100404 uskey）与 `d89e32a8-d667-4338-b212-cc717b9c6fb3`（Beacon 签名组件与重启清缓存）。这两份讲的是 4100404 及签名组件；本文档讲另一码 4100406，互不重叠。

## 用户诉求与结论
用户贴出错误 `[acp-proxy: upstream HTTP 403: {"code":4100406,"msg":"非法请求"}]` 问「这又是什么情况」，随后要求先查出首行改写设置的当前值。结论：4100406 是上游**内容过滤 / 非法请求**，与签名、风控、账号状态无关；典型成因是 system prompt 首行被识别成 agent 产品名之类内容。修法只有一条——改写 system 首行。检查点结束时用户已自行把首行模式改成 `always`，磁盘证实已落盘，且本轮回复由 marvis/main-auto 生成，链路已通。

## 三个业务码各自唯一修法（lib/index.js:7864-7886 marvisFailure）
- `4100403` 登录态过期 → 到「账号池」重新登录（401）。
- `4100404` uskey 未被接受 → 问题在设备指纹出票；换首行、换账号都无效。
- `4100406` 非法请求 / 内容过滤 → 首行改写才是修法。
报错带 `acp-proxy:` 前缀 = 上游原始 403 被代理层直接透传，不是插件翻译后的中文归因；可能未触发插件改写逻辑，或换句后上游仍拒。

## 首行改写源码（C:/dsh-home/profiles/desktop/node_modules/dsh-xdpool/lib/index.js）
- `:7785` `MARVIS_FALLBACK_FIRST_LINE = "You are Marvis, Tencent's AI assistant."`
- `:7791-7794` `normalizeFirstLineText`：trim、换行折空格；空串回落兜底句。
- `:7796-7797` `normalizeFirstLineMode`：只认 always/blocked/off，其余当 off（防配置写坏改别人 prompt）。
- `:7811-7838` `rewriteFirstLineInMessages`：只改第一条 system/developer 消息第一行，其余不动；兼容 string 与多模态 [{type:'text',text}] 数组（只改第一个文本块、位置不动）；返回 {messages, changed}。
- `:7897-7902` firstLine = {mode, text}；`always` 模式 `:7902` 发前强制改写。
- `:8065-8083` HTTP 非 2xx：只有 code===4100406 且 mode==="blocked" 且 !retriedFirstLine 才改写重发一次；4100404 明确不重发；always 模式不重发。
- `:8088-8102` 流内错误帧：4100406 且 blocked 且 !retriedFirstLine 且 !emittedAny（还没吐 delta）才重发，避免两遍半截话。
- schema `:46311-46316`：`marvisFirstLineMode` = union(off/blocked/always).default("blocked")；`marvisFirstLineText` = string().default("")；两者 `asVolatile`（卡片改完即时生效、宿主每次请求现读，无需重启）。
- `:47331-47336` saveOptions 走 setSetting；`:47926-47928` 暴露 firstLine 给宿主。

## 设置端点与鉴权（为何外部读不到实时值）
- `:3736` `POOL_MARVIS_OPTIONS_PATH = "/dsh-xdpool/marvis/options"`；`:9502-9534` GET 返回 {ok, mode, text, effective}，POST 保存，`if (!trust(req)) 403 origin-not-trusted`。
- 前端 lib/client.js:13603 `fetch(POOL_MARVIS_OPTIONS_PATH, { credentials: "same-origin" })`、:13612 POST——无显式 token，靠宿主 webview 的 same-origin cookie。
- PowerShell 直接 GET http://127.0.0.1:53506/dsh-xdpool/marvis/options 得 401；旧端口 58950 拒绝连接（DSH 已重启、GUI 新端口 53506）。ego 独立浏览器无桌面会话凭据，同样 401。故外部只能靠「磁盘证据 + 源码默认值」推断，不能实时回读。

## 设置落盘位置（实测）
- 用户改前：全盘（C:/dsh-home、AppData/Roaming/@deepseek-ai 下 json/yaml/db/leveldb，ASCII 与 UTF-16LE 双编码）均无 `marvisFirstLine` 显式写入 → 走 schema 默认 mode=blocked、text=""（兜底句）。
- 用户改后：`C:/dsh-home/profiles/desktop/cordis.patch.yml` 第 2665 行附近出现 `marvisFirstLineText: ""` 与 `marvisFirstLineMode: always`（明文），证实改动已落盘。
- 副作用提醒：`always` 每轮都把 system 首行换成兜底句，模型看不到原 prompt 第一行；若发现「忘了第一句设定」，改回 `blocked` 更温和。

## 工具教训（避坑）
- 宽泛正则 grep 会命中 index.js 内嵌的整套 SDK schema 转储文本、污染输出 → 限定行号范围（-TotalCount 46000）或用精确字面量。
- Electron Local Storage leveldb 值可能是 UTF-16LE，仅 ASCII 搜会漏。
- cost-meter 账本里的 `provider:"xdpool"` 是计费记录，与设置无关。
- 端点 401 是宿主 webview 会话校验，外部进程/独立浏览器都进不去，勿反复重试。
