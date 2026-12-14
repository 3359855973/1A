---
id: "e99f5d72-5ca7-4ecb-8651-ecb479a9fe8a"
title: "即梦 jimeng-novel 短剧 CLI 安装、登录授权与 ffmpeg / H.265 成片链路（Windows，2026-12-01）"
description: "Windows 上绕过 schannel/curl 故障安装 jimeng-novel 1.0.13 与 jimeng-drama Skill、device-flow 登录授权、可用性与画布自检、npmmirror 装 ffmpeg 6.1.1、compose/frames 实测、H.265+AAC 编码方案与 h265aac 脚本"
status: "active"
created_at: "2026-12-01T11:28:26.766Z"
updated_at: "2026-12-01T11:28:26.766Z"
content_hash: "d6edbbc1f852864557c9e2f27183b8e2888021e6840b805b6b010f5d6963127b"
source_paths:
  - "草稿/novel-cli.sh"
  - "草稿/install.ps1"
  - "草稿/install.py"
  - "草稿/package.tar.gz"
  - "草稿/ffmpeg-dl/E01.frames.png"
session_ids:
  - "mnemon-run-v1-27adeefc-b104-400a-8461-219eba71f2cd"
memory_body_ids:
  []
---

# 即梦 jimeng-novel 短剧 CLI 安装、登录与 ffmpeg / H.265 编码链路（Windows，2026-12-01）

本机：Windows 10.0.26300，MSYS Bash，用户 `星玥-Alocasios`，`DSH_HOME=C:\dsh-home`，cwd `C:\agents\Claw\默认工作区`。
任务：安装即梦短剧 CLI（`jimeng-novel`）与配套 Skill `jimeng-drama`，完成登录授权与可用性验证，再补装 ffmpeg 并确定成片编码方案。
相关文档：`bf8417b3-d2f4-429d-83a0-82e288e3c061` 记录了**另一套**工具 dreamina-canvas CLI 的安装；两者共用同一个 schannel 证书障碍与 device-flow 授权模式，可对照阅读，但包结构、安装器参数、Skill 名完全不同，不可混用命令。

## 一、最终落地状态（已实测）

| 项 | 值 |
|---|---|
| CLI 版本 | `jimeng-novel 1.0.13 (17f3192c424303d4c4b211fd4f52b07b25245ae1)` |
| 可执行文件 | `C:\Users\星玥-Alocasios\.local\share\jimeng-novel\releases\jimeng-novel-1.0.13-windows-amd64-34ae94da15e4\jimeng-novel.exe` |
| Skill | `C:\dsh-home\skills\jimeng-drama`（符号链接，指向上述 release 的 `skills\jimeng-drama`） |
| PATH | 用户级已写入该 release 目录（新开终端才生效） |
| 登录账号 | 星玥，个人空间 `team_id=0` |
| 凭据 | `renewal: auto`，到期 2026-12-02 00:58，到期前后任意命令自动续期，无需重登 |
| 积分 | 35 |
| ffmpeg | 6.1.1-essentials_build-www.gyan.dev，`C:\agents\ffmpeg\bin`（ffmpeg.exe + ffprobe.exe，共 158M），用户级 PATH 已加 |

## 二、前置障碍：本机 curl / curl.exe 全部失效

任何 https 下载都报同一句：

```
curl: (35) schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS (0x8009030e)
```

PowerShell 里调 `curl.exe`同样失败。**根因是环境变量 `NODE_EXTRA_CA_CERTS=C:\dsh-certs\steamtools-root.pem` 干扰 schannel 凭证初始化。**

可行替代（实测）：Python `urllib.request.urlopen` 与 Node `fetch` 均正常。调用子进程前先 `os.environ.pop('NODE_EXTRA_CA_CERTS', None)`，否则子进程内的 curl 仍会挂——安装器内部就是用 curl 下载的，必须传净化后的 env。

结论：官方那条 `curl -s https://jimeng.jianying.com/novel-cli | bash` 在本机一次都跑不通，必须换成「先下载、再本地执行」。

## 三、安装器是三层嵌套，直接跑内层 install.py 最省事

1. `novel-cli.sh`（355 行）检测到 `MINGW*|MSYS*|CYGWIN*` 后，把内嵌的 `DEFAULT_WINDOWS_INSTALLER_BASE64` 解成 `install.ps1` 交给 powershell。
2. `install.ps1`（24085 字节，42 行）里又嵌了一层 base64 的 `install.py`（16418 字节）。
3. `install.py` 才是真正的安装逻辑，参数：`--package-file`（离线安装，跳过下载）、`--prefix`（默认 `~/.local/share/jimeng-novel`）、`--skills-dir`（可重复）、`--no-skills`、`--no-modify-path`。

发布包 URL（脚本内 `DEFAULT_PACKAGE_URL`）：
```
https://lf3-static.bytednsdoc.com/obj/eden-cn/psj_slcvu_hupthlyk/ljhwZthlaukjlkulzlp/jimeng-novel/versions/1.0.13/scm-1.0.0.531/general/package.tar.gz
```
共 67641645 字节，Python 下载约 9 秒。

实际安装方式（绕过全部 curl）：
```python
env = dict(os.environ); env.pop('NODE_EXTRA_CA_CERTS', None)
env['TEMP'] = env['TMP'] = env['TMPDIR'] = r'...\草稿\tmp'   # 见下条权限说明
subprocess.run([sys.executable, 'install.py',
                '--package-file', '<package.tar.gz 绝对路径>',
                '--skills-dir', r'C:\dsh-home\skills'],
               env=env, capture_output=True, text=True)
```

**两个坑**：
- 在 workspace-write 沙箱下首次失败：`Installation failed: [WinError 5] 拒绝访问: 'C:\Users\...\AppData\Local\Temp\dsh-...\jimeng-install-...'`。需要 danger-full-access，并把 TEMP/TMP 指到工作区内。
- Python heredoc 里写裸 Windows 路径会被 bash 吃掉反斜杠，报 `OSError: [Errno 22] Invalid argument: 'C:agentsClaw默认工作区草稿\x0cfmpeg-dl\\...'`。**改用正斜杠 `C:/agents/...` 即可。**

**Skill 目录为什么要显式指定**：install.py 默认装到 `~/.agents/skills`，但 DSH 实际从 `C:\dsh-home\skills` 发现 Skill（`~/.agents/skills` 当时只有一个无关的 weread-skills）。所以必须 `--skills-dir C:\dsh-home\skills`，否则装了 DSH 也看不见。包里只有 `jimeng-drama`，`jimeng-ecom-drama` 不会创建。

## 四、登录授权（device flow，实测流程）

`jimeng-novel login --help` 的要点：
- `--non-interactive`：只返回授权链接和 challenge，不开浏览器、不等待。
- `--wait --device-code <code> --timeout 180s`：等待已有授权，完成凭据交换。
- `--restart` 仅与 `--non-interactive` 同用。
- 返回 `data.status=authorization_required|logged_in|reused`；有 `nextCommand` 就执行；返回 `waitActive=true` 则继续读原进程。
- 不并发 login/wait/logout。40011=等待超时（用同一 deviceCode 续等），40014=授权过期（才 `--restart`）。

实操：先 `login --non-interactive -j` 拿到 `challenge.verificationUriComplete`，同时做两件互不阻塞的事——后台 job 跑 `login --wait --device-code '<code>' --timeout 180s -j`，另用 `powershell Start-Process '<授权URL>'` 在系统默认浏览器打开。用户确认后 job 返回：

```json
{"data":{"status":"logged_in","state":{"loggedIn":true,"expiresAt":"2026-12-02T00:58:45.9486311+08:00"}}}
```

**链接打开 ≠ 已登录**，以 job 返回 `status=logged_in` 或 `jimeng-novel status` 的 `logged_in:true` 为准。

## 五、可用性验证结果与命令坑

已验证通过：`status`（logged_in、renewal=auto）、`account get`（星玥 / team_id=0）、`space list`（仅 0 个人空间）、`credit get`（35 分）、`model list --type image`（17 个）、`model list --type video`（9 个）、`promotion get -j`（`{"active":false}`，当前无渠道活动）。

两个参数坑：
- `model describe` 用 **`--model-id`**，不是 `--model`。写错返回 `INVALID_ARGUMENT: unknown flag --model for model describe`，hint 会列出合法参数。
- `canvas delete` 必须 **`--project-id <id>`**，位置参数报 `INVALID_ARGUMENT: unexpected positional argument`。

画布链路自检（不花积分）：在空目录 `init --title "CLI自检-可删"` → 拿到 projectId 与 `https://jimeng.jianying.com/novel/detail/canvas?projectId=<id>`，初始化 `status=succeeded`、`preDeducted=0`；`canvas get` 正常读回；`canvas delete --project-id <id>` 返回 `deleted:true`。自检目录用 PowerShell `[Microsoft.VisualBasic.FileIO.FileSystem]::DeleteDirectory(...,'OnlyErrorDialogs','SendToRecycleBin')` 送入回收站，并解析 `C:\$Recycle.Bin\<SID>\$I*` 的 UTF-16 路径字段确认命中，才认定删除合规。

参考价（`model describe --model-id`）：`seedream_4.5` 3 积分/张（2K）；`Seedance_2.0_mini` 24 积分/4 秒（720p）。

## 六、ffmpeg 安装：winget 不可用，走 npmmirror

- `winget install --id Gyan.FFmpeg --exact --silent ...` 后台跑 3 分多钟**零输出**、进程悬挂，判定卡死（需 `job_kill` + `Stop-Process -Name winget -Force`）。**本机不要再试 winget 装 ffmpeg。**
- 下载源实测：gyan.dev 官方包（119467219 字节）只有 **16–49 KB/s**；GitHub BtbN 直接 TimeoutError；`registry.npmmirror.com` 的 `@ffmpeg-installer/win32-x64` 4.1.0 有 7359 KB/s 但版本太老。
- **最终方案：npmmirror 的 ffmpeg-static 镜像** `https://registry.npmmirror.com/-/binary/ffmpeg-static/b6.1.1/`，下 `ffmpeg-win32-x64.gz`（29581307 字节）与 `ffprobe-win32-x64.gz`（29521644 字节），各 3 秒左右（8–9 MB/s），gzip 解压即得可执行文件。解压出来**就是 gyan.dev 的 6.1.1-essentials 静态构建**，含 libx264 / libx265 / aac / libass / libfreetype / libmp3lame / libvpx / nvenc。
- 落地 `C:\agents\ffmpeg\bin\`，共 158M，用户级 PATH 追加（`[Environment]::SetEnvironmentVariable('Path', ..., 'User')`）。

## 七、compose / frames 端到端自检（不花积分）

用 lavfi 造两段 360x640 2s 素材 a.mp4 / b.mp4 + 手写 SRT：

```
jimeng-novel compose --clip a.mp4 --clip b.mp4 --srt E01.srt --out E01.mp4
→ 时长: 4.00s  360x640  25fps  2 段
  字幕: 已烧录（libass，字体 Microsoft YaHei）
  接缝: E01.seams.png（1 处，每处左边是前一段尾帧、右边是后一段首帧）
```

ffprobe 确认 h264 + aac、4.000000s。再 `jimeng-novel frames E01.mp4 --every 1` 出 `E01.frames.png`（990x438），命令行同时打印时长/分辨率/音轨 dB/镜头切换点。**目视抽帧图：四格时间码正确、双色分段正确、中文台词烧录清晰——中文字体链路确认可用（这是最容易翻车的一环）。**

## 八、成片编码：定为 H.265 + AAC

`ffprobe` **不能编码**，它只是 `Simple multimedia streams analyzer`，实测 `ffprobe -i in.mp4 -c:v libx265` 直接报 `Failed to set value 'libx265' for option 'c:v': Option not found`。转码只能用 ffmpeg。

**已定方案与实测命令**（用户确认「那就用h265+aac吧」）：

```bash
ffmpeg -i 输入.mp4 \
  -c:v libx265 -preset medium -crf 26 -pix_fmt yuv420p -tag:v hvc1 \
  -x265-params log-level=error \
  -c:a aac -b:a 128k \
  -movflags +faststart -y 输出.mp4
```

三个非默认参数的理由（都是踩过的）：
- `-tag:v hvc1`：苹果生态（QuickTime / iPhone 相册）只认这个 tag；不写是 `hev1`，Mac 上黑屏。
- `-movflags +faststart`：moov 前置，网页/分享场景可边下边播。
- `-x265-params log-level=error`：不加会往 stderr 刷二十几行 x265 日志。

体积/参数参考：`-crf` 默认取 26；真实拍摄素材建议 23 更稳，纯色/简单画面 28 也看不出。实测源为纯色 lavfi 画面时 h265 反而变大（89 KB → 285 KB），这是源本身无信息量导致，不代表 h265 表现。

**flac 的结论**：MKV 里 FLAC 是标准配置，`-c:a flac` 转 `.mkv` 零兼容问题；`.mp4` 只能用 `fLaC` 私有 tag 硬塞（`codec_tag_string=fLaC`），老播放器/手机相册/部分剪辑软件会认成无声。且从 AAC 母版转 FLAC 只增大体积、不提音质。故不采用。

**与 compose 的先后顺序（重要）**：`jimeng-novel compose` 固定输出 **H.264 + AAC 48k 立体声**，帮助原文写明「所有片段重新编码（H.264 + AAC 48k 立体声）」，参数表里没有任何编码器/CRF 选项。所以工序必须是「片段 → compose 出带字幕成片 → 再 h265aac 转 H.265」。**顺序反了会让字幕烧录阶段又解回 h264 重编码一次，白折腾还多一代损失。**

## 九、配套小脚本

`C:\agents\ffmpeg\bin\h265aac`（bash，已 chmod +x，与 ffmpeg 同目录共用一份）：

```bash
h265aac 输入.mp4                # → 输入.h265.mp4，CRF 26
h265aac 输入.mp4 成片.mp4 23    # → 指定输出和 CRF
```

行为：打印源文件 ffprobe 摘要 → 转码 → 打印结果摘要；**同名输出自动编号 `xxx.h265.1.mp4`，绝不覆盖**（实测二次运行输出「同名文件已存在，改写到: E01.h265.1.mp4」），与 `jimeng-novel compose`「不覆盖、旧版进 old/」的规矩一致。

## 十、遗留

- `C:\agents\Claw\默认工作区\草稿\ffmpeg-dl\` 尚有约 57M 过程文件（两份各 29M 的 .gz 源包 + 自检素材），已列入待清理清单等用户点头，按硬盘规矩不得擅自删。
- `jimeng-ecom-drama` 未随包提供，如日后需要电商短剧流程需另行确认来源。
