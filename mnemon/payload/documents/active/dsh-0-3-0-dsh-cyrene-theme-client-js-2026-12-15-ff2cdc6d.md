---
id: "ff2cdc6d-be24-4851-8394-87cbc457b029"
title: "DSH 0.3.0 升级后 dsh-cyrene-theme 输入框占位文字重叠：根因与 client.js 修复（2026-12-15）"
description: "0.3.0-rc.2 重构 composer 占位后主题的 ::after hack 与原字叠印：占位 div 未建立定位上下文 + sessionId 走 conversation.input.placeholder slot；记录 client.js 的三处修复、语法验证与取证踩坑"
status: "active"
created_at: "2026-12-15T02:00:16.553Z"
updated_at: "2026-12-15T02:00:16.553Z"
content_hash: "36f436d9ba3566e93ac7c6ad47845ab5538a065b610eea4262acbd6794cdf7ba"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-57027953-558b-4d76-83b6-628d156fb225"
memory_body_ids:
  []
---

# DSH 0.3.0 升级后 dsh-cyrene-theme 输入框占位文字重叠：根因与修复（2026-12-15）

## 环境
- Windows，cwd `C:\agents\Claw\默认工作区`；DSH 桌面端，GUI `http://127.0.0.1:57312`。
- 宿主版本：`C:\dsh\resources\app.asar\dsh\package.json` = @deepseek-ai/dsh-desktop-runtime `0.3.0-rc.2`（app.asar 是单个约 244MB 文件，内部路径只能用 read 单文件读，或 pwsh 里 [System.IO.File]::ReadAllBytes + UTF8.GetString + IndexOf 取整段）。
- 主题文件：`C:/dsh-home/profiles/desktop/node_modules/dsh-cyrene-theme/lib/client.js`（手写 CJS bundle，CSS 是模板字面量字符串）。

## 现象
用户把 DSH 升到 0.3.0、启用 dsh-cyrene-theme 后，对话框输入框里出现两串占位文字叠印（原生占位串与主题招呼语「有问题？有任务？来找昔涟♪」挤在同一行左端）。欢迎语（hero）横排正常，属另一处独立问题。

## 根因（两层，均已取证）
主题原实现（client.js:1090-1119 占位 CSS）：靠前缀白名单选 `[data-composer-input][data-placeholder^="发消息或创建任务"] + [data-composer-placeholder]`，把这些元素 `color:transparent`，再用 `::after{content:PLACEHOLDER_TEXT;position:absolute;left:0;top:0;white-space:nowrap}` 写回招呼语。前缀白名单四条（发消息或创建任务 / 描述你想要构建的内容 / Message or run a task / Describe what you want to build）与 0.3.0 词典**仍然匹配**，所以不是选择器失配。

真实失配有两点：
1. **定位上下文缺失**：0.3.0 的 `[data-composer-placeholder]`（`aria-hidden=true` 的可编辑区紧邻兄弟 div）未建立定位上下文，主题的 `::after{position:absolute;left:0;top:0}` 逃到最近的已定位祖先，正好钉在可编辑区原生占位字上 → 叠印。
2. **slot 链渲染**：0.3.0 有 sessionId 时，占位内容由 `conversation.input.placeholder` slot 链渲染（fallback 才回 placeholderText），可含 `<kbd>` 等自带颜色/背景的内联 JSX；单靠 `color:transparent` 盖不住这些子元素。

## 证据链
- app.asar 词典（idx≈38238313）：`placeholder.default`=`发消息或创建任务, / 调用指令, @ 文件或对话`，`placeholder.hero`=`描述你想要构建的内容, / 调用指令, @ 文件或对话`；en 对应 Message/Describe 两句。
- app.asar DraftEditor（idx≈38437615）：结构为 `ComposerContentEditable[data-placeholder]` +`showPlaceholder && jsx('div',{id,"aria-hidden":true,className:css.placeholder,"data-composer-placeholder":true,children: placeholderSessionId===void 0 ? placeholderText : renderSlotChain('conversation.input.placeholder',{sessionId},{fallback:placeholderText})})` + DecoratorPortals。占位 div 确为紧邻兄弟，因 aria-hidden 不进无障碍树。
- CUA 无障碍树：composer 组仅一个 `Edit` 节点（可访问名即完整占位串）+ 工具栏按钮，无任何独立占位子节点——与「占位 div aria-hidden」一致。
- 主题常量：client.js:108 `const PLACEHOLDER_TEXT = "有问题？有任务？来找昔涟♪"`。

## 修复（已写入 client.js 占位 CSS 段）
1. 透明规则块加 `position:relative`，让 `::after` 的定位基准绑到占位 div 自身。
2. 新增四条 `+ [data-composer-placeholder] > *{visibility:hidden}`（对应四条前缀），连同 slot 渲染的子元素（含 kbd 背景）一起藏掉。
3. `::after` 规则内加 `visibility:visible`，确保主题招呼语照常显示。
前缀白名单与招呼语常量均未改动，状态提示（会话不可用 / 排队插话 / 选择工作区等）保持原样。

## 验证状态
- `node --check client.js` → `SYNTAX_OK`；PLACEHOLDER_TEXT 常量完好；四处改动标记齐全。
- **未做运行时验证**：主题 CSS 是插件加载时注入的，需用户在 DSH 窗口 `Ctrl+R` 刷新渲染进程后肉眼确认输入框只剩主题招呼语、不再叠字。若仍有残留重影，用 CUA 无障碍树复核实际渲染节点层级。

## 取证踩坑（可复用）
- 9230 端口 CDP 是 `dsh-experimental-inspector`，连上的是 **Node 宿主上下文**（`document is not defined`，无 Target 域），0.3.0 渲染层无 CDP 通道。
- 主题自带活页面取证路由 `/cyrene/report`、`/cyrene/state` 在 GUI 登录令牌墙后，HTTP 直取返回 401。
- 本模型无视觉 provider（modlens 报 No vision provider is set up），截图读不到；**CUA getAccessibilityTree 是当时唯一能读活页面结构的通道**（须先 await getApp / getWindow）。
- `node --check` 检查模板字面量里的 CSS 改动是否破坏 JS 语法，是低成本有效的把关手段。

## 相关文档
- `291995c8-57ff-47db-9a41-490715f86df9`：欢迎页横排→竖排的 CSS 冲突排查（同插件、不同问题：欢迎页 headline）。
- `a2ca0f7a-7c39-417f-8c4a-dc93972855a3`：欢迎语竖排真根因（flex min-content）与 hero.css 免改 node_modules 修复。

## 维护注意
改动在 `node_modules`，重装/升级 dsh-cyrene-theme 插件会被覆盖，需重新打补丁。
