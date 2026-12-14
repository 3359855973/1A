---
id: "a2ca0f7a-7c39-417f-8c4a-dc93972855a3"
title: "已结案：昔涟主题欢迎语竖排的真根因（flex min-content）与 hero.css 免改 node_modules 修复（2026-12-08）"
description: "修正前一份误判文档：竖排真因是官方 _headline 为 flex、艺术字允许换行使 min-content 退化为一字宽，叠加 _fishHitbox 46px 固定槽位；修复改写入 cyrene-theme.json 的 hero.css 注入点（含 A/B 实测数据、注入规则、验证与踩坑）"
status: "active"
created_at: "2026-12-08T12:06:52.310Z"
updated_at: "2026-12-08T12:06:52.310Z"
content_hash: "d6b1ef047a5629b911515fe6f67386e7cba2b14b2aadaf3fcdcf3ddf7b568b8c"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-ea008b5c-343c-4731-be1b-630c736247ab"
memory_body_ids:
  []
---

# 已结案：昔涟主题欢迎语竖排的真正根因与「不依赖 node_modules」的修复方式（2026-12-08）

> 本文**修正并取代**同主题文档 `291995c8-57ff-47db-9a41-490715f86df9`（该文把根因记为 headline 的 grid 列宽特异性冲突、并停在两次未验证的补丁尝试）。真实机制不是 grid，修复也已改为落在配置里。

## 结论先行

- 真正原因：官方的 `_headline` 是 **flex** 容器（不是 grid），昔涟艺术字**允许换行**导致 flex 的 min-content 退化为「一个字宽」，整行被压成约 33px 窄柱 → 六个字逐字竖排。叠加昔涟形象被塞进官方给「那条鱼」预留的 **46px 固定槽位** `_fishHitbox`，剩余宽度更不够。
- 因此前两轮写 `grid-template-columns`（含加 `!important`）**全部无效**——属性打在 flex 容器上根本没参与布局，这才是「!important 也压不动」的原因，而不是特异性不够。
- 最终修复不写 node_modules，而是写进插件自带的配置字段 `C:/dsh-home/cyrene-theme.json` → `hero.css`。

## 证据链

- 官方 `HeroShell.module.css`：`.WOwLGG_headline{display:flex;flex-wrap:wrap;justify-content:center;align-items:center;gap:12px 10px;font-size:26px;font-weight:500;line-height:32px}`。
- 插件侧 `dsh-cyrene-theme/lib/client.js:978` 原本只写 `[class*="_headline"]:has(.cyre-hero){grid-template-columns:auto}`；源码注释自述「把 grid 那版的首列从 34px 放开」——作者当时也按 grid 理解，属已知的历史误判。
- 形象槽位被钉死：`HeroShell.module.css` 的 `.WOwLGG_fishHitbox{flex:0 0 auto;display:inline-flex}` ＋ `@michengai/dsh-codex-ui/lib/client.js` 的 `[data-phase=hero] [class*="_composerHero"] [class$="_fishHitbox"]{width:46px;height:46px}`。
- A/B 实测（只给 `.cyre-hero-title-text` 加 `white-space:nowrap`）：修复前 txt `33x240` / hero `158x240`；修复后 txt `184x40` / hero `309x72` → 横排成立。

## 生效中的补丁（写在配置里，插件升级不丢）

落点：`C:/dsh-home/cyrene-theme.json` 的 `hero.css` 字段（读自 `$DSH_HOME/cyrene-theme.json`，`dsh-cyrene-theme/lib/index.js:273`）。

```css
/* 昔涟主题补丁：欢迎语横排
   官方 _headline 是 flex 容器（不是 grid），宽度由内容天然撑开；
   昔涟艺术字一旦允许换行，min-content 就退化为「一个字宽」，
   于是整行被压成窄柱、六个字逐字竖排。锁死 nowrap 之后才横得起来。
   形象被塞进官方给「那条鱼」预留的 46px 固定槽位（_fishHitbox），
   槽位不放开，艺术字仍然没有足够宽度。 */
[class*="_headline"]:has(.cyre-hero){width:fit-content;max-width:100%}
body[data-dsh-cyrene] [class*="_headline"]:has(.cyre-hero) [class*="_fishHitbox"]{width:auto;height:auto;flex:0 0 auto}
.cyre-hero-title-text{white-space:nowrap}
@media (max-width: 620px){
  body[data-dsh-cyrene] .cyre-hero-title-text{white-space:normal}
}
```

窄屏那一档特意把 `nowrap` 放开，回到正常换行，免得手机上整行顶出屏幕。

## 可复用的注入点（关键操作知识）

`dsh-cyrene-theme` 自带一个自定义 CSS 注入入口，无需改 `node_modules`：

- 配置文件字段：`C:/dsh-home/cyrene-theme.json` → `hero.css`（字符串）。
- 或走 fenced 路由：`POST http://<gui>/cyrene/state`，body 带 `rev`（必须，版本不符会被拒）＋ `{hero:{css}}`；`GET` 同路由读回快照。
- 落地方式（`lib/client.js:1235 heroCssText`）：内容**含 `{`** 则当作整段规则原样追加；**只含声明**则自动包进 `.cyre-hero-title-text{...}`。
- 写入独立的 `<style data-plugin-css="dsh-cyrene-theme-hero">`，位于主题样式**之后**（同权重即可盖默认，作者注释原文如此）。
- `normalizeHeroCss` 会把「与默认 `HERO_TITLE_CSS_DEFAULT` 完全相同」的值存成空串，所以默认渐变那段别原样回存。
- 同族可调项还有 `hero.title`（欢迎语文本）、`hero.image`（形象，包内相对路径）。

## 验证与踩坑

- 验证路径：改 `hero.css` → 重载页面 → 进「新会话」→ 看欢迎语横排。本次 `rev` 由 44 走到 47，标题恢复为「Hi~好久不见🎵」，截图 `C:\dsh-home\attachments\hero-fix-final.png`。
- 配置改动可能**要重新进一次新会话/硬刷新**才可见（插件启动时先读一次宿主状态）。
- 想确认后端是否真的收到配置，直接读 `GET /cyrene/state` 比看界面可靠。
- 改 `client.js` 的坑（历史，已不再需要）：文件是 **CRLF**，用 `\n` 拼的 `string.replace` 会静默失败；`node --check` 可做语法兜底。
- 收尾后已把 `client.js` 完全还原为原版（`diff` 只余自己加的注释/规则，`grep fit-content` 计数 0），并用 `node --check` 复核。
- `@michengai/dsh-codex-ui` 那处临时改动（`:not(:has(.cyre-hero))` 排除）也完整还原，`grep 'not(:has(.cyre-hero))'` 计数 0。
- 桌面自动化：`ControlStatus.state` 会因用户动鼠标变 `user` 并抛 `USER_CONTROL`，等约 6–10 秒回 `ready` 再操作；`Screenshot`/区域截图返回里有 scale＋origin，Click 坐标 = 图坐标 × scale（带 region 时再加 origin）；`App` 工具切窗口用 `name` 而非 `window_name`。
- 清理纪律（本机）：一律 `Microsoft.VisualBasic.FileIO.FileSystem` + `SendToRecycleBin`，事后解码 `C:\$Recycle.Bin\<SID>\$I*` 校验记录确实出现。

## 留下的思路教训

- 「加了 `!important` 还不变」基本就否证了「特异性不够」这条假设，应当立刻转向「属性是否作用在该元素的真实布局模式上」。
- 插件注释里的自我解释（此处「grid 那版」）可能是过时的历史判断，不能当事实引用。
