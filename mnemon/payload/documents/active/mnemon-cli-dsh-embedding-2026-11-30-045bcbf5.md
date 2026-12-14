---
id: "045bcbf5-8436-4113-b265-cbb0b763b08f"
title: "mnemon CLI 与 DSH 记忆空间对接：安装、数据目录统一与 embedding 接入（2026-11-30）"
description: "mnemon CLI 与 DSH 记忆空间对接的安装、目录统一、provider 迁移、embedding 接入与踩坑记录"
status: "active"
created_at: "2026-11-30T06:44:34.694Z"
updated_at: "2026-11-30T06:44:34.694Z"
content_hash: "0bee8cb74c07fd3ccd8830543a7a34627eb97ad2c0661cb65dd51d68f9591d48"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-6227858d-a8b6-4c83-9939-53efdbfa5f9f"
memory_body_ids:
  []
---

# mnemon CLI 与 DSH 记忆空间对接实录（2026-11-30）

本机 Windows（用户 星玥-Alocasios，主机 LAPTOP-LS32D7C）。目标：装好 mnemon CLI 与 byterover-cli，并让 CLI 与 DSH 的 mnemon 插件共用同一份记忆库、同一个 embedding。

## 一、最终落地状态（已验证）

| 项 | 值 |
|---|---|
| mnemon CLI | `@mnemon-dev/mnemon` v0.2.15，bin 在 `C:\Users\星玥-Alocasios\AppData\Roaming\npm\mnemon.cmd` |
| byterover-cli | v3.16.1，bin 名 `brv`，同目录 `brv.cmd` / `brv` / `brv.ps1` |
| 统一数据目录 | `C:\agents\mnemon`（DSH 与 CLI 共用） |
| 数据库 | `C:\agents\mnemon\data\default\mnemon.db` |
| embedding | Ollama `http://localhost:11434` + `nomic-embed-text:latest`（274MB，3072B 向量） |
| 向量覆盖率 | 100%（`mnemon embed --status`） |

## 二、数据目录归属：DSH 到底写哪个库

这是整件事最容易踩空的地方。DSH 侧配置在 `C:\dsh-home\profiles\desktop\cordis.patch.yml` 的 `- id: mnemon` 段，其中 `storageScope: custom` / `dataDir: C:\agents\mnemon`。

但**改配置不等于立刻生效**：DSH 主进程只在启动时读一次。实测发现配置被写入后（mtime 13:04），运行中的进程（12:13:33 启动）仍按旧逻辑写 `C:\Users\星玥-Alocasios\.mnemon`。判据是往两个库各写一条带唯一标记的记忆，再 grep 数据库看落在哪边——只有重启 DSH 后配置才真正生效。

代码依据（dsh-mnemon v0.5.57，`C:\dsh-home\profiles\desktop\node_modules\dsh-mnemon\lib\index.js`）：

- `resolveGlobalDataDir()` 读环境变量 `MNEMON_DATA_DIR`，缺省 `~/.mnemon`
- `storageDirectory()` 按 `storageScope` 分支：`global` → `~/.mnemon`；`custom` → `config.dataDir`；`workspace` → `<cwd>/.mnemon`；`workspaces` → `<dataDir>/workspaces/<id>`
- `resolveConfig()`：`storageScope = config.storageScope ?? (dataDir 未定义且无 legacyPacks ? "global" : "custom")`

CLI 侧对齐方式：设用户级环境变量 `MNEMON_DATA_DIR=C:\agents\mnemon`（`[Environment]::SetEnvironmentVariable(...,'User')`），或用全局参数 `--data-dir`。注意 `mnemon` 的 `--data-dir` 默认值就显示为 `C:\agents\mnemon`，说明它会读该环境变量。

memory-spaces 这个 source 启动 runner 时**显式传** `["--data-dir", effectiveDataDir()]`（见 `dsh-mnemon-source-memory-spaces/lib/index.js`），不依赖环境变量——所以环境变量只解决 CLI 手动调用，DSH 侧仍由配置决定。

## 三、Provider 与记忆空间的迁移

数据目录一换，`state/memory-providers.json` 里的绝对路径就全都指向旧目录。纯拷贝不够，必须改写路径。

做法：拷 `memory-providers.json` 到新目录 → 递归把字符串里的 `C:\Users\星玥-Alocasios\.mnemon` 全部替换成 `C:\agents\mnemon` → 重启。迁移后 `byterover` / `holographic` / `supermemory` 三个 service 与两个 memory body（`holographic-ed80defc...`、`byterover-83d5a119...`）都恢复正常登记。

注意：迁移前确认过旧目录里 `state/holographic/store.json` 根本不存在，两个 provider 空间本来就是空的，因此没有数据损失。**迁移这类配置前先核对源数据是否真实存在，别把"配置里写着"当成"里面有数据"。**

## 四、embedding 接入

Ollama 装好后拉模型：

```
ollama pull nomic-embed-text      # 274MB
curl -s http://localhost:11434/api/embed -d '{"model":"nomic-embed-text","input":"你好"}'
```

DSH 配置（`cordis.patch.yml` 的 mnemon 段）：

```yaml
embedding:
  enabled: true
  endpoint: http://localhost:11434
  model: nomic-embed-text
  protocol: auto
```

之前没有 Ollama 时该开关被关成 `false`，因为指向不存在的服务会让每次写入都报 `unembedded`。

存量记忆补向量用 CLI（这是关键命令，DSH 设置页的 Test status 够不到全体存量）：

```
mnemon embed --status     # 看覆盖率
mnemon embed --all        # 补写所有未带向量的条目
mnemon embed <id>         # 单条
```

实测：`succeeded: 12, failed: 0`，覆盖率 8% → 100%。

验证写入是否真带向量，不能只看返回里有没有 `unembedded` 字段。`insights` 表有 `embedding BLOB` 列，直接用 `node:sqlite` 只读查询最可靠：

```js
// 列：id, content, category, importance, tags, entities, source, access_count,
//     stored_at, created_at, updated_at, deleted_at, last_accessed_at, embedding, effective_importance
const { DatabaseSync } = require('node:sqlite');
const db = new DatabaseSync('C:/agents/mnemon/data/default/mnemon.db', { readOnly: true });
db.prepare('SELECT id, length(embedding) AS n FROM insights').all();
```

`length(embedding)` 为 3072 即已嵌入，NULL 即未嵌入。注意表里没有 `createdAt` 列，排序要用 `created_at`。

## 五、踩坑清单（都踩过并解决）

1. **npm 全局缓存被沙箱拦**：默认缓存 `AppData\Local\npm-cache` 报 EPERM；用 `--cache <工作区本地目录>` 绕过。
2. **`AppData\Roaming\npm` 目录原本不存在**：mkdir 被沙箱拒绝，必须 danger-full-access 才能创建。
3. **首次 `mnemon status` 报 `mkdir ...\data\default: Access is denied`**：补建目录后正常。
4. **PowerShell 脚本里硬写中文路径会被按 ANSI 解码成乱码**（`星玥` → `鏄熺帴`），导致 `Test-Path` 返回 NOT_FOUND。改用 `Join-Path $env:USERPROFILE '.mnemon'` 绕开。
5. **`powershell -NoProfile -Command "...$_.X..."` 会被 MSYS/bash 吃掉 `$_`**，刷一长串报错。查进程改用 `tasklist`，或把 PowerShell 写成 `.ps1` 文件再 `-File` 执行。
6. **`mnemon remember` 没有 `--category`**，参数是 `--cat/--imp/--tags/--entities/--source/--no-diff`。写错会报 `unknown flag`。
7. **`mnemon show` / `mnemon forget` 需要完整 UUID**，传前缀会报 `no rows in result set` / `not found or already deleted`。
8. **brv 冷启动 6.5–9.7s**，而 byterover provider 的 `checkStatus` 超时是 15s（`dsh-mnemon-provider-byterover/lib/index.js` 的 `run(body,["status"],15e3,signal)`）。核显机器上容易撞线报 `ByteRover did not respond within 15000ms`，属状态显示问题，不影响记忆读写。
9. **byterover provider 在 win32 上的调用方式**：把 `brv.cmd` 解析成 `process.execPath`（Electron）+ `bin/run.js`，注入 `ELECTRON_RUN_AS_NODE=1`；工作目录 `<dataDir>\state\byterover\default`。remember 走 `brv curate --`，search 走 `brv query --`。

## 六、删除纪律（本机专属）

`workspace-write` 沙箱下 `[Microsoft.VisualBasic.FileIO.FileSystem]::DeleteDirectory(...,'SendToRecycleBin')` 会**静默永久删除**；只有 `danger-full-access` 才真进回收站。删完必须解码 `C:\$Recycle.Bin\<SID>\$I*` 校验：`$I` 文件偏移 24 起是 UTF-16LE 的原路径，对得上才算安全（本次 `$IL16VSW.mnemon` 解出 `C:\Users\星玥-Alocasios\.mnemon`，确认入站）。

## 七、未决 / 可选

- `brv` 的 `Account: Not connected`、`Context Tree: Not initialized`——不影响本地使用，只有要用云端 push/pull 同步才需 `brv` 登录。
- 用户自行拉了 `qwen3:4b`（2.5GB），实测核显 CPU 推理一次简短应答约 14.5s，偏慢；同机跑 embedding 这类小模型才是划算搭配。
- byterover provider 的 15s 超时是否调大，未定。
