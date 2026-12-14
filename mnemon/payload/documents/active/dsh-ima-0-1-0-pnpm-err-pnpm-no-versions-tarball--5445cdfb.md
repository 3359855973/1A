---
id: "5445cdfb-6614-4d1b-90b8-fa9ca1b8a545"
title: "dsh-ima 0.1.0 pnpm ERR_PNPM_NO_VERSIONS 根治（tarball 直链，2026-12-04）"
description: "desktop profile 因 dsh-ima 在 npmjs 下架导致 ERR_PNPM_NO_VERSIONS 的根因、tarball 直链修复的四处精确编辑、frozen 与完整 install 验证、备份回退与 pnpm 路径"
status: "active"
created_at: "2026-12-04T08:56:04.124Z"
updated_at: "2026-12-04T08:56:04.124Z"
content_hash: "9dd726c6a498c333c9aa933da98b7d609e2edff8dd9222c7298b6cace8efd944"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-54ae7f11-222c-422e-8df0-af3258348e0d"
memory_body_ids:
  []
---

# dsh-ima pnpm ERR_PNPM_NO_VERSIONS 根治（2026-12-04，Windows desktop profile）

## 环境
- Windows，MSYS Bash；用户 星玥-Alocasios；DSHHOME=C:\dsh-home；cwd C:\agents\Claw\默认工作区；danger-full-access。
- 系统 node v26.13.0（C:/Program Files/nodejs/node.exe）。
- DSH 自带 pnpm 11.28.5：C:/dsh-home/dsh-runtimes/dsh-primary-runtime/dependencies/pnpm/bin/pnpm.mjs；配套 node：C:/dsh-home/dsh-runtimes/dsh-primary-runtime/dependencies/node/bin/node.exe。用法：`"<node>" "<pnpm.mjs>" install ...`（pnpm 不在 bash PATH，corepack 也没有）。

## 问题
- 用户报错（原样）：`[ERR_PNPM_NO_VERSIONS] No versions available for dsh-ima. The package may be unpublished.`，`This error happened while installing a direct dependency of C:\dsh-home\profiles\desktop`；供应链检查先通过（533 entries / 7.9s）。日志里的 `Update available! 11.28.5 → 12.26.0` 是 pnpm 自更新提示，非 bug。
- 用户目标：选「方案3，一劳永逸」——根治，让该错误不再复现。

## 根因（已核实）
- `dsh-ima@0.1.0` 在官方 npmjs 已下架：`https://registry.npmjs.org/dsh-ima` 返回 200 但 `versions=[]`、`dist-tags` 为空。
- npmmirror 仍有：`https://registry.npmmirror.com/dsh-ima` 返回 `latest=0.1.0`、`versions=["0.1.0"]`；tarball `https://registry.npmmirror.com/dsh-ima/-/dsh-ima-0.1.0.tgz` HTTP 200、6205 字节、`sha512-H69Kx3IkW1/8LY3zPGRiftmRVE9j5xJQ5B3YHFQnXzI3vrDfH0pkHtb0AmJ2AfQcPe5Ocw41ZmNth9fVAUQ9Wg==`（与 lockfile 完全一致）。
- profile 的 .npmrc 只有 `registry=https://registry.npmmirror.com/`；用 `^0.1.0` 范围解析时，pnpm 若读到 npmjs 的空 packument（陈旧缓存或源覆盖）即抛 ERR_PNPM_NO_VERSIONS。供应链检查走 mirror 所以通过。
- 教训：本机 `npm view` 会撞 npm-cache EPERM（C:\Users\星玥-Alocasios\AppData\Local\npm-cache\_cacache\tmp）；改用 run_code 里 `fetch()` 直取 registry JSON。

## 采用的修复（方案3：tarball 直链，绕开版本范围解析）
改前备份：
- C:/dsh-home/profiles/desktop/package.json.bak-20261204-164215
- C:/dsh-home/profiles/desktop/pnpm-lock.yaml.bak-20261204-164215

四处精确编辑（URL = https://registry.npmmirror.com/dsh-ima/-/dsh-ima-0.1.0.tgz）：
1. C:/dsh-home/profiles/desktop/package.json:28：`"dsh-ima": "^0.1.0"` → `"dsh-ima": "<URL>"`。
2. C:/dsh-home/profiles/desktop/pnpm-lock.yaml importer（原 80-82）：`specifier: ^0.1.0` / `version: 0.1.0` → `specifier: <URL>` / `version: <URL>`。
3. C:/dsh-home/profiles/desktop/pnpm-lock.yaml packages（原 1498-1505）：key `dsh-ima@0.1.0:` → `dsh-ima@<URL>:`；`resolution` 增加 `, tarball: <URL>` 并新增 `version: 0.1.0`；integrity 不变；engines `{node: '>=18.0.0'}`、peerDeps `@deepseek-ai/dsh-tools >=0.1.0 (optional)` 不变。
4. C:/dsh-home/profiles/desktop/pnpm-lock.yaml snapshots（原 3927）：`dsh-ima@0.1.0: {}` → `dsh-ima@<URL>: {}`。

## 验证（均在隔离目录，未碰真实 profile 的 node_modules）
- 隔离测试证 tarball 直链可被 pnpm 解析：`install --lockfile-only --ignore-scripts` EXIT 0（3.6s），生成的 lockfile 格式含 tarball 字段、version 0.1.0、integrity 一致。
- 真实 profile `install --frozen-lockfile --lockfile-only --ignore-scripts` EXIT 0（`✓ Lockfile passes supply-chain policies`）——package.json 与 lockfile 完全一致。
- 复制真实 package.json/pnpm-lock.yaml/.npmrc/pnpm-workspace.yaml 到隔离目录跑完整 `install --no-frozen-lockfile --ignore-scripts` EXIT 0；`dsh-ima 0.1.0` 出现在依赖清单，全程无 ERR_PNPM_NO_VERSIONS。注：隔离目录用 `--frozen-lockfile` 会因另一个本地 link 依赖 `@local/dsh-ai-product-developer-preset` 的相对路径（`link:../../../Users/...` 复制后基准变了）报 ERR_PNPM_OUTDATED_LOCKFILE，与 dsh-ima 无关；真实 profile 里该路径正确。
- 真实 profile 的 node_modules/dsh-ima 仍为 0.1.0，IMA 工具正常。

## 收尾状态
- 备份保留可回退：还原上面两个 .bak 文件即可回到 `^0.1.0`。
- 验证遗留过程文件待用户确认是否清理（约 974MB）：C:/agents/Claw/默认工作区/.dshima-fulltest、C:/agents/Claw/默认工作区/.dshima-tarball-test、C:/dsh-home/profiles/desktop/.probe_dshima.cjs。按硬盘规矩清理需先列表、用户点头，且 danger-full-access 下移回收站后校验 $Recycle.Bin。
- 同内容已写入「昔涟」长期记忆（cyrene_memory_add，id mem-mx8qxsz5-6w3h3）。
