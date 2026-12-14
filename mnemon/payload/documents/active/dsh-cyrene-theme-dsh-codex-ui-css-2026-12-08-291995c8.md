---
id: "291995c8-57ff-47db-9a41-490715f86df9"
title: "dsh-cyrene-theme 与 dsh-codex-ui 欢迎页横排变竖排的 CSS 冲突排查（2026-12-08）"
description: "两个 DSH 插件叠加时自定义欢迎语由横排变竖排的根因（headline grid 列宽 CSS 特异性冲突）、两次修复尝试与状态、运行时取证路由与待办交接"
status: "active"
created_at: "2026-12-08T11:13:23.495Z"
updated_at: "2026-12-08T11:13:23.495Z"
content_hash: "62c0f3310f76ee546ffb1bd5f0fae71cdb8988b44cb11c4f4d1a57a631f41ce9"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-d5e7b119-7658-4405-91cb-cca64a09d801"
memory_body_ids:
  []
---

# dsh-cyrene-theme 自定义欢迎页与 dsh-codex-ui 输入框增强的横排→竖排 CSS 冲突（2026-12-08）

## 环境
- Windows，cwd `C:\agents\Claw\默认工作区`，danger-full-access；DSH 桌面端，GUI `http://127.0.0.1:61113`（dsh web 认证 token 拦截，未能做运行时验证）。
- 插件目录：
  - `C:/dsh-home/profiles/desktop/node_modules/dsh-cyrene-theme/lib/client.js`（3875 行，手写 CJS bundle，CSS 常量从第 119 行起，注入到 `<style data-plugin-css="dsh-cyrene-theme">`）
  - `C:/dsh-home/profiles/desktop/node_modules/@michengai/dsh-codex-ui/lib/client.js`
- 另存在一份副本：`C:/agents/Claw/默认工作区/.dshima-fulltest/node_modules/dsh-cyrene-theme/lib/client.js`（未确认运行时加载哪一份）。
- 用户配置 `C:/dsh-home/cyrene-theme.json`：`hero.title="Hi~好久不见🎵"`（波浪号），`hero.image="meme/俏皮眨眼.png"`，`hero.css=""`，enabled；`theme.enabled=true`，rev=44。

## 现象与线索
- 同时开启「dsh-cyrene-theme 自定义欢迎页」和「dsh-codex-ui 的 Codex 输入框增强」模块时，欢迎语从横排变成竖排（每字独占一行、呈一列）。单开任一个都正常。
- 全仓库 grep：两个插件源码里**都没有** `writing-mode` / `text-orientation` / `vertical-rl` / `vertical-lr`。竖排不是显式声明，而是 grid 列宽被覆盖后窄列挤压的结果（列宽≈一字宽）。
- 初始误判：以为是 `.cyre-bg-veil` 背景色纱（client.js:331-343，`--cyre-bg-dim` 默认 0.6）导致界面发暗；已排除，与竖排无关。

## 根因（CSS 特异性冲突）
- 昔涟主题 `dsh-cyrene-theme/lib/client.js:978`：欢迎语经 `conversation.hero.brand.mark` 槽位挂在 `[class*="_headline"]` 行；源码注释说明宿主默认首列 34px（给官方鱼 logo），有昔涟形象时须放开为 auto，否则 72px 头像被压扁：
  · `[class*="_headline"]:has(.cyre-hero){grid-template-columns:auto}`
- codex 输入框增强 `dsh-codex-ui/lib/client.js:12245`（改动后行号 12246）：其 CHANGELOG 记载「Enlarge the welcome logo to 46px and the headline to 34px」，注入更高特异性规则把首列钉回 46px：
  · `[data-phase=hero] [class*="_composerHero"] [class$="_headline"]{grid-template-columns:46px auto auto;font-size:34px;line-height:44px}`
- 特异性：主题约 (0,2,0)（`[class*=]` + `:has(.cyre-hero)`），codex 约 (0,3,0)（三个属性/类限定 + 后代）。codex 胜出 → `auto` 被 46px 覆盖，配合 `font-size:34px`（≈一字宽）→ 每字换行成竖列。

## 修复尝试与状态
1. 方案一（已撤回）：给主题 client.js:978 规则加 `!important`。用户反馈**无效**。这个失败是重要信号——纯特异性解释不足以覆盖运行时行为，可能有其他机制（如运行时加载的是另一份副本、或生成 DOM 结构/容器查询参与）。
2. 方案二（已落地，未验证）：撤回方案一，改 codex 规则加排除条件，让有昔涟形象时该规则不生效、横排交回主题 auto 规则：
   ```css
   /* 有昔涟欢迎形象时排除，避免 46px 窄列把艺术字挤成竖排（横排交回主题自己的 auto 规则） */
   [data-phase=hero] [class*="_composerHero"] [class$="_headline"]:not(:has(.cyre-hero)){grid-template-columns:46px auto auto;font-size:34px;line-height:44px}
   ```
   位置：`dsh-codex-ui/lib/client.js:12246`。两文件 `node --check` 均通过。

## 待办 / 交接注意
- 用户需重载 DSH 肉眼确认；截至记录时方案二**未做运行时验证**。
- 若仍竖排：用插件自带的活页面取证路由 `/cyrene/report`（`dsh-cyrene-theme/lib/index.js:2143` GET / 2147 POST，仅存内存）读取真实 DOM 的 `grid-template-columns`/`display`/`width`；并排查 `.dshima-fulltest` 下另一份副本是否为实际加载源。
- 两处修改都在 `node_modules` 内，重装/升级插件会被覆盖，需重新打补丁。
- `nlink=1`、非符号链接，改动不会经 pnpm store 波及其他项目。
