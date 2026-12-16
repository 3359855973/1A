---
id: "d89e32a8-d667-4338-b212-cc717b9c6fb3"
title: "dsh-xdpool 3.4.3 Marvis Beacon 签名组件：目录纠错、拷入验证与重启才能清缓存（2026-12-16）"
description: "重试仍报「缺少设备指纹组件」的真实根因是 DSH 进程缓存了缺失结论；记录四文件真实路径、SHA-256 验签、源码缓存机制与重启修复。接续 f70abb30-c7e1-49a5-8904-41f1ba68ecd3。"
status: "active"
created_at: "2026-12-16T06:38:57.348Z"
updated_at: "2026-12-16T06:38:57.348Z"
content_hash: "628bd4b22a4c163a32d0ad2592ddbd554213d2992e6f1feed9f8ec73d936802d"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-53dd9d23-7b89-4b03-819f-53996cec8ed0"
memory_body_ids:
  []
---

# dsh-xdpool 3.4.3 Marvis Beacon 签名组件：目录纠错、拷入验证与重启才能清缓存（2026-12-16）

## 与前一份文档的关系
本文档接续并纠正 `f70abb30-c7e1-49a5-8904-41f1ba68ecd3`（《dsh-xdpool v3.4.0 Marvis「风控校验」误报根因与升级路径》）。前文档判断「本机未找到 win32-native、客户端偏旧」不完整：四份签名文件其实就在 Program Files 下的客户端目录里，只是插件的自动探测没找到。

## 用户诉求与最终状态
用户说（m00473 附近，paraphrased）：重试后仍报「聊天请求需要官方 Beacon SDK 现签 uskey，但组件不可用：缺少设备指纹组件 beacon_napi.node / qimei.dll / beacon_sdk.dll / beacon_wrapper.dll（目录 C:\Users\星玥-Alocasios\.dsh\marvis-native）。已中止请求，不会用随机票去撞 4100404。」——要求解释含义。检查点结束时诊断完成：不是缺文件，是运行中的 DSH 进程缓存了「缺失」结论；修复动作是把四文件拷进缓存目录（已完成、已验证），并需重启 DSH 让模块重新加载。父代理未替用户重启宿主（会中断当前会话与工具链），已请用户重启后再验证。

## 关键路径（本机实测）
- 四份签名组件实际位置：`C:\Program Files\Tencent\Marvis\Application\1.60.3800.92\win32-native\`；另有副本 `C:\Program Files\Tencent\MarvisData\Component\Marvis\Marvis\win32-native\`。
- 插件只认的缓存目录：`C:\Users\星玥-Alocasios\.dsh\marvis-native\`（由 `homedir()/.dsh/marvis-native` 得出，或 `MARVIS_NATIVE_DIR` 覆盖）。
- 注册表：`Marvis` DisplayVersion=1.60.38.11、DisplayIcon=`C:\Program Files\Tencent\Marvis\Application\Uninstall.exe`、InstallLocation 为空；另有「腾讯应用宝移动应用引擎」5.10.81.10。

## Authenticode 验签与拷贝（已完成）
四份文件 Get-AuthenticodeSignature 全部 Status=Valid、Subject=CN=Tencent Technology (Shenzhen) Company Limited...；大小：beacon_napi.node=3727912、qimei.dll=944760、beacon_sdk.dll=2676264、beacon_wrapper.dll=3670056。已拷入 `.dsh\marvis-native\`，逐文件 SHA-256 与原件全 match=True；检查点记录的哈希前缀：beacon_napi.node=BDD4D4A6831336E4...、qimei.dll=B0AD092DBC806A23...、beacon_sdk.dll=8B7FFDFE2AD4DBCF...、beacon_wrapper.dll=62FBB0A9E3585735...。
全新 node 进程复刻插件检测：`missing=[]`、`LOAD_OK`、`INIT_OK`；`beacon_napi.node` 导出 init/setCommonParams/getCommonParams/reportEvent/reportRealtimeEvent/shutdown/getQimei/checkIsIoaNetwork/getUskey/setLoginIdentity。

## 源码证据（`C:\dsh-home\profiles\desktop\node_modules\dsh-xdpool\lib\index.js`，v3.4.3）
- 6464: `const MARVIS_NATIVE_BASE = join(homedir(), ".dsh", "marvis-native");`；6466–6471: `MARVIS_BEACON_FILES = ["beacon_napi.node","qimei.dll","beacon_sdk.dll","beacon_wrapper.dll"]`。
- 6491–6494 `nativeLoadDir()`：`MARVIS_NATIVE_DIR` 优先，否则只认缓存目录；6496–6498 `missingIn(dir)` 用 `existsSync`。
- 6500–6504 `resetMarvisNative()`：`marvisNativeDir = void 0; marvisBeacon = void 0; marvisBeaconError = ""`。
- 6506–6514 `nativeDir()` 注释「解析 native 目录，只做一次」，`if (marvisNativeDir !== void 0) return marvisNativeDir;`。
- 6516–6534 `loadMarvisBeacon()`：`if (marvisBeacon !== void 0) return marvisBeacon;`；缺文件时写 `marvisBeaconError = 缺少设备指纹组件 ...` 并 `marvisBeacon = null`。6537–6539 `createRequire(...)(join(dir,"beacon_napi.node"))` 与 `mod.init(MARVIS_BEACON_APP_KEY, MARVIS_BEACON_APP_VERSION)`。
- 6479 `MARVIS_BUS_ID = process.env["MARVIS_USKEY_BUSID"] ?? "marvis";`；6475–6479 APPKEY=0WIN06Y06DKV1IUQ、APP_VERSION=1.60.3400.35。
- 6881–6914 `ensureMarvisNative(options)`：`force` 时 `resetMarvisNative()`、遍历 `sourceCandidates()`、验签后 `copyVerified()`；6980 是报错文案出处。
- 3738 `POOL_MARVIS_NATIVE_PATH = "/dsh-xdpool/marvis/native"`；9548–9550 GET→`marvisNativeStatus()`；9552–9555 POST→`ensureMarvisNative({force:true})`。
- 3576–3597 `originTrusted(req, trusted=[])`：无 Origin 或字面量 "null" 才直接放行，否则比对 trustedHosts。实测从外部 GET/POST 该端点均返回 `401 Unauthorized`（不带/带 Origin 都是）；故 force 刷新无法从外部触发。

## 为什么重试无效（根因）
文件在拷入之前，当前 DSH 进程第一次调用 `loadMarvisBeacon()` 时目录为空，于是把「缺失」写进模块级 `marvisBeacon=null`；之后 6529 行直接返回旧值，根本不再读盘。只有 `resetMarvisNative()` 能清掉，而它只在 `ensureMarvisNative({force:true})` 里被调用，该端点被 401 挡住。因此同一进程内重试多少次都报同一句话；重启 DSH 让模块重新加载后即可看到四文件。

## 工具教训
- 全盘递归 `Get-ChildItem -Recurse` 搜四个文件在 120s 超时；改为限定根目录 + `-Depth 3/5` 才完成。
- 诊断此类问题要区分「磁盘状态」与「进程内缓存」：用全新进程复刻检测逻辑可证伪「文件缺失」假设。
- 父代理已写记忆 `mem-mxpqup0e-25s2v`（Marvis 本地签名四件套缓存目录与文件来源），此处仅作引用不重复。
