---
id: "61822163-ca64-4af5-9248-8614a4122d72"
title: "小云雀 Pippit CLI（Windows）安装卡死、二进制恢复与非 VIP 登录死锁（2026-12-01）"
description: "npm EBUSY 与 GitHub postinstall 下载卡死的现象与恢复步骤（.cli-kBRS4cQv 二进制回填）、generate_ak 对非 VIP 返回 ret=3 导致的登录死锁与授权页 permission_denied UI、3 套 xyq 技能落地位置、CLI 能力地图，附即梦报价快照与 Windows 命令行踩坑"
status: "active"
created_at: "2026-12-01T11:52:35.584Z"
updated_at: "2026-12-01T11:52:35.584Z"
content_hash: "b2e3a0404bd002e91d2df366972909ef8a856729cba3c1781267697591a9505e"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-74a2c5a9-bd77-4e1d-bf2f-fea1a34169e8"
memory_body_ids:
  []
---

# 小云雀 Pippit CLI 在 Windows 上的安装卡死、二进制恢复与非 VIP 登录死锁（2026-12-01）

本机：Windows（MSYS Bash），用户 `星玥-Alocasios`，`DSH_HOME=C:\dsh-home`，cwd `C:\agents\Claw\默认工作区`，danger-full-access。
任务：安装 `@pippit-dev/cli` 并登录，最终因会员门槛无法完成；本文件记录**可复用的安装故障处理**与**登录为何必然失败**，避免以后重复踩同样的坑。
相关文档：`e99f5d72-5ca7-4ecb-8651-ecb479a9fe8a`（即梦 jimeng-novel CLI 安装/登录/ffmpeg 链路，最终改用该套）；`bf8417b3-d2f4-429d-83a0-82e288e3c061`（dreamina-canvas CLI）。

## 一、最终落地状态

| 项 | 值 |
|---|---|
| 包版本 | `@pippit-dev/cli@1.0.57`（全局，`%APPDATA%\npm\node_modules\@pippit-dev\cli`） |
| 命令名 | **`pippit-tool-cli`（无 `pippit` 别名）**，`--version` 输出 `1.0.57` |
| 结构 | launcher `scripts/run.js`（node）→ 真正二进制 `bin/pippit-tool-cli.exe`（13413376 B） |
| 随包技能 | 3 套装到 `C:\Users\星玥-Alocasios\.agents\skills`：`xyq-skill` / `xyq-short-drama-skill` / `xyq-marketing-skill` |
| DSH 可见性 | 已用 junction 链到 `C:\dsh-home\skills`，DSH 技能目录能识别这三项 |
| 登录 | **不可完成**（非 VIP，见第四节） |
| 遗留 | `%APPDATA%\npm\node_modules\@pippit-dev\.cli-kBRS4cQv` 约 **14.8 MB** 旧版残留，待用户点头后进回收站 |

## 二、`npx @pippit-dev/cli@latest install` 为什么失败

1. **前台必超时**：整条 install 远超 120s 工具预算，必须 `run_in_background`。
2. **npm 重装阶段报 EBUSY**（原文）：
   ```
   npm error code EBUSY
   npm error syscall rename
   npm error path C:\Users\星玥-Alocasios\AppData\Roaming\npm\node_modules\@pippit-dev\cli
   npm error dest C:\Users\星玥-Alocasios\AppData\Roaming\npm\node_modules\@pippit-dev\.cli-kBRS4cQv
   npm error errno -4082
   npm error EBUSY: resource busy or locked, rename
   ```
   原因：旧版目录被占用时 npm 无法 rename 覆盖。
3. **postinstall 下载二进制卡死**：`node scripts/install.js` 内部走
   `cmd.exe /c curl --ssl-revoke-best-effort --fail --location --progress-bar --show-error --connect-timeout 10 --max-time 600 --max-redirs 3 --output %TEMP%\pippit-tool-cli-0enIkf\pippit-tool-cli-1.0.57-windows-amd64.zip https://github.com/Pippit-dev/cli/releases/download/v1.0.57/pippit-tool-cli-1.0.57-windows-amd64.zip`
   GitHub release 在本机极慢/挂起，进程长期 Running 不结束。另有 npm 警告：该包 postinstall 未在 allowScripts 放行（`npm config set allow-scripts=@pippit-dev/cli --location=user` 可放行，未执行）。
4. **典型半成功形态**：npm 已把旧目录 rename 成 `.cli-kBRS4cQv` 并装回新版 `cli`，但 `cli\bin` 是**空的**（0 文件）——此时 `pippit-tool-cli` 可用性取决于旧目录里的 exe。

## 三、恢复步骤（实测有效）

`.cli-kBRS4cQv\bin\pippit-tool-cli.exe` 仍在时，直接复制回新版包即可：

```powershell
$base = Join-Path $env:APPDATA 'npm\node_modules\@pippit-dev'
$oldBin = Join-Path $base '.cli-kBRS4cQv\bin\pippit-tool-cli.exe'
$newBinDir = Join-Path $base 'cli\bin'
if (-not (Test-Path -LiteralPath $newBinDir)) { New-Item -ItemType Directory -Path $newBinDir -Force | Out-Null }
Copy-Item -LiteralPath $oldBin -Destination (Join-Path $newBinDir 'pippit-tool-cli.exe') -Force
```

校验：`pippit-tool-cli --version` → `1.0.57`。包目录应含 checksums.txt / LICENSE / package.json / README.md 与 bin、cmd、dist、internal、scripts、skills。

**教训**：以后遇到该包的 install 卡住，先确认 `bin\pippit-tool-cli.exe` 是否存在，不要盲目重跑整条 npx install（会再触发一次 GitHub 下载）。

## 四、登录死锁：非 VIP 永远登录不上（这是根因，不是网络问题）

- `pippit-tool-cli login` 会打印授权地址并起本地回调端口（如 `127.0.0.1:60023`，确认 LISTENING）：
  `https://www.xiaoyunque.com/cli/pippit-tool-login?auth_protocol=1&callback=http%3A%2F%2F127.0.0.1%3A60023%2Fpippit-tool%2Fcallback%3Fstate%3D...&cli_version=1.0.57&device_id=...&random_secret_key=...&source=pippit-tool-cli`
  等待约 300s 后报「等待网页授权超时，请重新登录」（exit 1）。
- 授权页（web 会话已登录时会直接进入）文案为「小云雀 CLI 正在为此设备申请专用 Access Key」，按钮「授权小云雀 CLI」；页面同时弹出促销 modal（heroImage + `.lv-modal-mask`，z-index 1001）会**吃掉按钮点击**——元素命中判定要用 `document.elementFromPoint` 核对，别只看 click 是否"成功"。
- **真正的拦截在后端**：对应接口 `/api/biz/v1/user/generate_ak` 对非 VIP 返回
  `{"ret":"3","errmsg":"非vip用户，无法使用该功能"}`
  所以授权页上那个「开通会员」弹窗不是广告，而是 `permission_denied` 分支的 UI。**非会员没有任何绕过路径，只能等用户开通会员。**
- 登录状态查询：`pippit-tool-cli status` → `{"logged_in":false,"source":"browser"}`；配置目录 `C:/Users/星玥-Alocasios/.pippit_tool_cli` 只有一个 `version-check.json`（39 B），无凭证文件。
- 未登录时多条子命令（如 `get-credit-balance`）会**静默挂起**直到超时，排查一律加 timeout。

## 五、CLI 能力地图（1.0.57）

子命令：canvas / download-result / erase-video-subtitle / generate-image / generate-video / get-credit-balance / get-thread / ip / list-thread-file / login / logout / marketing / model / query-result / short-drama / space / status / update / upload-file / video-super-resolution / watermark。
`canvas` 子命令：`canvas command list|describe|schema|guide|run --canvas-id <id>`；全局 `--team-id`（0 = 个人空间）。
`install` 只接受 `--source`，其它参数报 `Invalid install argument or missing value`；`PIPPIT_CLI_INSTALL_PACKAGE` 可覆盖版本。
`cmd/update/update.go:97` 用 `runInheritEnv(stderr, ["PIPPIT_CLI_SKIP_SKILLS=1"], "npm", "install", "-g", "--prefer-online", "--foreground-scripts", pkg)`。

## 六、结论与后续

- 3 套 xyq 技能已装好且 DSH 可见，但**每一步都要过 pippit CLI 鉴权**，与登录卡在同一道门上，现阶段实际不可用。
- 用户随后改走即梦（jimeng-novel）这条线。如需重启 pippit 线，前置条件是**账号开通会员**，其它排查无意义。
- 本次同时实测即梦报价（2026-12-01，余额 35 积分）：图片 `gpt_image_2_5_sunburst` 2 / `seedream_5.0` 3 / `nova_pro` 19 积分每张；视频 5 秒 720p `Seedance_2.0_mini` 30 / `Seedance_2.5_draft` 45（480p 样片）/ `wan3.0` 70 / `Seedance_2.5_flash` 75 / `Seedance_2.5` 100 / `kling_4.0` 125；`promotion get` 为 `active:false`（无渠道活动）。详见 `e99f5d72-5ca7-4ecb-8651-ecb479a9fe8a`。

## 七、Windows 命令行踩坑（与本文同批验证，通用）

- PowerShell 里不要写中文字面路径（经 MSYS 传递会乱码），用 `$env:APPDATA` / `$env:TEMP` / `$env:USERPROFILE` 拼。
- 不要用 `powershell -Command "..."`（MSYS 会改写 `$_/$n` 等变量），改为写 `.ps1` 再 `-File` 执行。
- `tasklist //FI` 在 MSYS 下参数解析失败；查进程用 `Get-CimInstance Win32_Process`。
- 本机无 `timeout` 命令；`job_output(wait:true)` 久等会拖垮整次 run_code，长任务用 `run_in_background` + 轮询。
