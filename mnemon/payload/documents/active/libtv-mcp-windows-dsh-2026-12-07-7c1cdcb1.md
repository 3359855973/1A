---
id: "7c1cdcb1-5129-4d9a-8e9a-98f6a1164c8d"
title: "LibTV MCP 授权排障与图生图工作流（Windows / DSH，2026-12-07）"
description: "LibTV OAuth 授权 URL 被 & 截断的排障与根治法；create_project→upload_ticket→PUT OSS→upload_complete→upload_media→create_node→update_node(参考边)→run=true→task_status→inspect_media 的完整图生图链路及各工具参数陷阱（search_models 需 action:search/nodeType；get_model 用 model 非 modelId；upload_ticket 需 file_name/file_size；upload_media 需 name；update_node 的 node 为字符串且需 projectId；leftAdd 为数组）。"
status: "active"
created_at: "2026-12-07T11:47:11.016Z"
updated_at: "2026-12-07T11:47:11.016Z"
content_hash: "62b6ce85fae7f93356be5da2ff37d6c326b45c708f548f4b19ece41fca0e03ff"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-24268eab-15ef-4170-abb9-2c63d0cf7767"
memory_body_ids:
  []
---

# LibTV MCP 授权排障与图生图工作流（Windows / DSH，2026-12-07）

环境：Windows，cwd `C:\agents\Claw\默认工作区`，DSH 文件策略 workspace-write。账号身份经 `doctor` 确认为「星玥的相机」（userId 13795999，activeTeamId=0，个人非会员），`executionAdmission` 三项全开（canvasRun/agentStart/videoSelection）。

## 一、授权排障（关键坑）

- 症状：`libtv_auth status` 长期 `unauthorized`；报 `{"error":"invalid_request","error_description":"client_id: Field required\ncode_challenge: Field required"}`。
- 根因：授权 URL 含 7 个 `&`。把链接复制/发到别处打开时，URL 在第一个 `&` 处被截断，`client_id`、`code_challenge` 等后续参数全部丢失。
- 根治：用 ego 浏览器 `ego_navigate` 直接打开**完整** authorize URL（不要经聊天/剪贴板中转）。路径形如 `https://mcp.liblib.tv/authorize?response_type=code&client_id=...&redirect_uri=...&scope=...&state=...&code_challenge=...&code_challenge_method=S256&resource=...`（含一次性 state/code_challenge，勿复用旧值；用 `libtv_auth(action=start)` 取当前有效链接）。
- 跳转链：`mcp.liblib.tv/authorize` → `www.liblib.tv/?mcp_oauth_transaction=...` → `www.liblib.tv/mcp/authorize?...`（标题「LibTV 授权」）；先弹登录（微信扫码 / 手机号 / 团队邮箱），用 `ego_wait_for_human` 等用户完成。
- 完成判据：页面显示「授权完成 / 可以关闭此页面」。随后 `libtv_auth` 会从 run_code 的 SDK 快照消失（再调报 `TypeError: tools.mcp__libtv__libtv_auth is not a function`），这正是完整 `mcp__libtv__*` 工具集已刷新的信号，不是错误。
- 授权只需一次，之后 refresh token 自动续期。

## 二、图生图完整链路（已实测跑通）

1. `mcp__libtv__doctor` — 确认身份/执行准入。
2. `mcp__libtv__get_capabilities` — 查工作流与模型发现入口。
3. `mcp__libtv__search_models({action:"search", nodeType:"image"})` — 注意必填 `action`/`nodeType`，空参报错。
4. `mcp__libtv__get_model({model:"<modelId>", nodeType:"image"})` — 参数名是 `model`，**不是** `modelId`；`inputContract.parameterSchemas.generate` 给出合法 creative 参数。
   - 本次选 `lib-image-2.6-s`（Lib Image 2.6 Pro）：支持 ratio=4:3、resolution=1K/2K/4K、quality=low..max、count=1/2/4；复杂指令理解好，适合「保人脸身份+复杂光影+图内文字」。
   - 其它候选：`qwen-image-3`（文字强）、`mj-v8.2`（电影感，count 固定 4）、`flux-3-image`（图内文字编辑）、`nebula-ultra`（最强编辑一致性）。
5. `mcp__libtv__create_project({name, idempotencyKey})` — 返回 projectId、projectContext、editorUrl。
6. 上传参考图：
   - `vision_materialize({image:"<attachmentId>"})` 拿到本地字节路径。
   - `mcp__libtv__upload_ticket({file_name, file_size, projectId})` — 必填 `file_name`/`file_size`；返回 uploadId、path、parts[].url（OSS 签名 PUT URL）。
   - Node `fetch(parts[0].url, {method:"PUT", body:bytes})` 直传，**不要**加任何 Content-Type/MD5 头（会 SignatureDoesNotMatch）。
   - `mcp__libtv__upload_complete({path, upload_id})` — 返回 file_ref + url。
   - `mcp__libtv__upload_media({fileRef, name, projectId, idempotencyKey})` — 参数是 `name`（不是 fileName）；返回 nodeId、resourceId。
7. `mcp__libtv__create_node({name, nodeType:"image", projectId, model, prompt, params:{ratio,resolution,quality,count}, idempotencyKey, run:false})` — 返回 subjectNodeId。
8. 接参考边：`mcp__libtv__update_node({node:"<生成节点ID>", projectId, prompt, leftAdd:["<参考图节点ID>"], idempotencyKey, run:false})`。
   - `node` 是**字符串**节点 ID；`leftAdd` 是**数组**。
   - 必传 `projectId`，否则 `PROJECT_REQUIRED`。
   - prompt 里用 `{{Image 1}}` 引用接入的参考图（服务会把 `{{Node <id>}}` 自动转成 `{{Image 1}}`）；成功后 read_node 显示 `modeType:"image2image"`、`imageList` 含参考节点。
9. 提交生成：同样 `update_node({node, projectId, run:true, idempotencyKey:<新key>})` — 返回 task_id（本次 `2026120719...`），status=accepted。
10. `mcp__libtv__task_status({task_id, project_id})` — 字段在 `structuredContent`：`outcome:"SUCCEEDED"`、`readiness:"TERMINAL_READY"`、`artifacts[].resource_id`。（按 `status` 字段轮询会拿到 undefined，要看 `outcome`。）
11. `mcp__libtv__inspect_media({node, projectId})` — 拿 `media.urls[0]`（永久资源 URL）、dimensions、mediaPersistence。
12. Node `fetch` 下载 URL 存盘。本次产出 2048×1536（4:3）PNG 约 4.6 MB。

## 三、幂等与恢复

- 所有写操作都带 stable `idempotencyKey`；重试同一 key 返回原始 receipt，不会重复扣费/建节点。
- 提交后若连接中断，用**同一** key 与参数恢复，不要新建付费任务；`cop_` 前缀是画布写回执，不等于生成任务。
- 参考图 URL 来自 OSS 永久路径（`libtv-res.liblib.art`），可长期访问；COS 签名下载链接有时效。

## 四、经验教训

- 各 MCP 工具参数名不统一，先用空参/错误调用触发 Pydantic validation 提示，比猜快。
- 授权完成后工具集切换是正常现象，别回头再调已消失的 `libtv_auth`。
- 经典伦勃朗「倒三角光斑」会被白纱蒙眼等设计替代，光影呈「上半暗/下半亮」变体；若要严格古典效果需在 prompt 强化。
