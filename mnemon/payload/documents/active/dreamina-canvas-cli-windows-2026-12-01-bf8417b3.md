---
id: "bf8417b3-d2f4-429d-83a0-82e288e3c061"
title: "即梦 dreamina-canvas CLI 安装、登录与可用性验证（Windows，2026-12-01）"
description: "Windows 上安装即梦画布 CLI 与 Skill 的完整可复用流程：schannel 证书错误绕行、install.ps1 -SourceDir 离线安装、DSH 技能目录联接、device flow 授权、可用性验证命令与图片模型清单"
status: "active"
created_at: "2026-12-01T11:05:25.037Z"
updated_at: "2026-12-01T11:05:25.037Z"
content_hash: "1202fa364e8da6b25942fbaefbb713aaa0b4c1e4567117bb693bfba8a2802485"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-78569d09-f87d-4e42-849c-fb41d9b36d6c"
memory_body_ids:
  []
---

# 即梦 dreamina-canvas CLI 安装、登录与可用性验证（Windows，2026-12-01）

本机：Windows 10.0.26300，MSYS Bash（niubash），用户 `星玥-Alocasios`，`DSH_HOME=C:\dsh-home`，cwd `C:\agents\Claw\默认工作区`。项目：安装即梦画布 CLI 与配套 Skill，并完成登录授权与可用性验证。

## 一、最终落地状态（已实测）

| 项 | 值 |
|---|---|
| CLI 版本 | 1.5.0，commit c801c438，buildTime 2026-11-27T10:42:01Z，edition public，distribution cn |
| 可执行文件 | `C:\Users\星玥-Alocasios\bin\dreamina-canvas.exe`（约 36M） |
| Skill 安装目录 | `C:\Users\星玥-Alocasios\.agents\skills\dreamina-canvas-cli`（约 356K） |
| DSH 技能发现 | 目录联接 `C:\dsh-home\skills\dreamina-canvas-cli` → 上述 Skill 目录；技能名 `dreamina-canvas-cli` 已被 DSH 识别 |
| 登录账号 | 星玥，userId 110672239766，isVip=false |
| 可用积分 | 35（回执 expiresAt 2026-12-01T15:59:59Z = 北京时间当晚 23:59） |
| 画布 | 未绑定，`canvas ls` 返回 items 空 |
| 服务端 | apiOrigin / passportOrigin 均为 https://jimeng.jianying.com |

## 二、踩到的关键障碍：schannel 证书错误（本次最可复用的一课）

本机 curl 与 PowerShell 的 `Invoke-WebRequest`(irm) 全部无法走 HTTPS：

- curl：`curl: (35) schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS (0x8009030e)`
- PowerShell：`irm : 基础连接已经关闭: 接收时发生错误`

**结论：任何安装/升级脚本不要经 curl 或 irm 下载，改用 Node 自带 CA 走 https 下载。** 三份官方安装脚本（install.ps1 / install.bat / install.sh）的重定向链最终都指向 `https://lf3-lv-buz.vlabstatic.com/obj/image-lvweb-buz/videocut/aigc/dreamina_canvas_cli/1_0_0_76/<name>`；制品基址 `https://jimeng.jianying.com/canvas-cli/install/1_0_0_76/`，下载 `dreamina-canvas_windows_amd64.exe`（37304320 字节）与 `skill.tar.gz`（132039 字节，33 个条目）。

## 三、安装方式：走 install.ps1 的离线 `-SourceDir` 模式

install.ps1 支持 `-SourceDir` 离线安装（不连 CDN，直接用本地已下载的二进制与 skill.tar.gz）。它会：写入 `%USERPROFILE%\bin\dreamina-canvas.exe` 与 `%USERPROFILE%\.agents\skills\dreamina-canvas-cli`；带 install-lock、stage 目录、二进制/Skill 双备份与失败回滚；校验 tar 内路径必须形如 `dreamina-canvas-cli/…` 且含 SKILL.md；并写用户 PATH。

实际命令：

```bash
powershell.exe -NoProfile -ExecutionPolicy Bypass -File <tmp>\install.ps1 -SourceDir <tmp>
```

**权限坑**：首次在 workspace-write 沙箱下失败，报 `New-Item : Access to the path 'bin' is denied.`——因为 `%USERPROFILE%\bin` 在工作区外。需要 danger-full-access 才能成功。

**让 DSH 发现 Skill**：单靠安装到 `%USERPROFILE%\.agents\skills` 不够，需建目录联接（cmd 的 `mklink /J` 在 MSYS 下没生效，用 PowerShell 建）：

```powershell
New-Item -ItemType Junction -Path 'C:\dsh-home\skills\dreamina-canvas-cli' -Target 'C:\Users\星玥-Alocasios\.agents\skills\dreamina-canvas-cli'
```

## 四、授权（Device Flow）实测流程

`auth login --format json` 非交互返回 `data.status=authorization_required` 与 `data.challenge`（deviceCode / userCode / verificationUri / verificationUriComplete / expiresAt）。要点：

1. 打开 `verificationUriComplete`（本次用 `Start-Process` 在默认浏览器打开，成功）。
2. 必须用 **`data.challenge.deviceCode`**（不是 userCode）等待：
   `dreamina-canvas auth wait --device-code '<deviceCode>' --timeout 5m --format json`
3. 本次回执：`data.status=logged_in`，`state.expiresAt` 为次日 00:58（约 6 小时）；不要用 `auth status` 轮询代替 `auth wait`。
4. 错误码：`40011` 单次等待预算用尽（可复用同一 deviceCode），`40014` 挑战过期（需重新 `auth login`）。不得因未完成就 `--force`。

## 五、可用性验证（均返回 `ok: true`）

- `dreamina-canvas --version` → 版本回执如上
- `auth account --format json` → 账号、积分、会员状态
- `canvas current --format json` → `currentCanvas: null`；`canvas ls` → `items: []`
- `model ls --type image --format json` → 11 个图片模型

**注意**：`model ls` 不带 `--type` 会以 error.code=2 报 `model ls requires type: image, video, or audio when no name is supplied.`

## 六、图片模型清单（`model ls --type image`，全部 vipRequired=false）

| canonical id | 展示名 |
|---|---|
| `seedream_5.5` | Seedream 5.5 |
| `seedream_5.0_pro` | Seedream 5.0 Pro |
| `seedream_5.0_lite` | Seedream 5.0 Lite |
| `seedream_4.7` | Seedream 4.7 |
| `seedream_4.5` | Seedream 4.5 |
| `high_aes_general_v50_flash` | Seedream 5.0 Flash |
| `jimeng_smart_image_v1` | 即梦 ImageMax 1.0 |
| `jm_image_model_anycook` | Anycook 1.0 |
| `jm_image_model_lib_26_f` | 图片模型 2.6 Flash |
| `jm_image_model_lib_26_s` | 图片模型 2.6 Pro |
| `jm_image_model_yc_mj82` | 图片美学模型 V8.2 |

均支持 t2i / i2i，比例 1:1、3:4、16:9、4:3、9:16、2:3、3:2、21:9。会员默认 Seedream 5.5 / 2K，非会员默认 Seedream 5.0 Lite / 2K；`vipRequired` 全为 false 但**服务端准入仍可能拦截**，不要以本地字段代替实际准入判断。

## 七、待办与遗留

- 画布尚未创建，需用户指定名称后 `canvas create '<name>' --use --non-interactive --format json` 取 `data.project.projectId`。
- 35 积分当晚 23:59 到期，用不用由用户决定；生成前必须走积分批准（报「本次最多消耗的积分」并获用户点头）。
- 临时文件可清理：`/tmp/jimeng-inspect`、`/tmp/jimeng-dist`（实际位于 `C:\Users\星玥-Alocasios\AppData\Local\Temp\dsh-liy53Y\`）。
