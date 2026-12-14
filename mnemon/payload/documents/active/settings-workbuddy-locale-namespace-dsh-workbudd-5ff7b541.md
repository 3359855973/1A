---
id: "5ff7b541-e705-4663-8b06-f667f41acccc"
title: "settings.workbuddy locale namespace 冲突：dsh-workbuddy-bridge 与 dsh-connect-workbuddy 双注册与卸载（2026-12-14）"
description: "两插件共用 settings.workbuddy locale namespace 致 zh 重复注册报错、重启无效的根因与精确证据，以及卸载 dsh-workbuddy-bridge、保留 dsh-connect-workbuddy 的处理与验证"
status: "active"
created_at: "2026-12-14T05:12:18.110Z"
updated_at: "2026-12-14T05:12:18.110Z"
content_hash: "cd89eabef878191f60a9eb9af144fd7540a3c9465e7f43b782408c7338aef011"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-93151e34-9b99-4e20-b7f0-b164774388f6"
memory_body_ids:
  []
---

# settings.workbuddy locale namespace 冲突（2026-12-14，desktop profile）

## 报错原文
- `本页面的插件未能完成同步；服务端的启用状态保持不变。`
- `dsh-workbuddy-bridge locale namespace "settings.workbuddy" already has locale "zh"`

用户反馈重启后未解决。

## 根因
两个功能重叠的 WorkBuddy 接入插件把中英文文案注册到同一个 locale namespace `settings.workbuddy`；后加载者注册 `zh` 时撞上先注册的那份，框架拒绝重复注册并抛错。第一句是浏览器端通用提示：插件 client 半边初始化失败，服务端（host）启用状态未受影响。
属于「运行时注册表同名资源只允许一份」的一类问题，与 dsh-image-gen 的 `duplicate exact route` 同类，但这次是 locale namespace 而非 webserver 路由。

## 关键证据
- `dsh-connect-workbuddy` v5.39.1：`C:\dsh-home\profiles\desktop\node_modules\dsh-connect-workbuddy\lib\client.js:17756` 定义 `const namespace = "settings.workbuddy";`，17757-17760 `ctx.locale.register(namespace, { zh, en })`；文案见 16116-16135（locales.ts）。
- `dsh-workbuddy-bridge` v0.6.0：`C:\dsh-home\profiles\desktop\node_modules\dsh-workbuddy-bridge\lib\client.js:2486` `const NS = "settings.workbuddy";`，2565-2568 `const t = ctx.locale.bind(NS); ctx.effect(() => ctx.locale.register(NS, { zh, en }))`；ENTRY_ID=`llm-workbuddy`、BUNDLE_NAME=`dsh-workbuddy-bridge`（见 2493、2514）。
- 两个 bundle 在 `list_bundles` 中均 `enabled: true`。`C:\dsh-home\profiles\desktop\package.json:46` 声明 `"dsh-workbuddy-bridge": "0.6.0"`，110 行在启用列表。

## 为什么重启无效
与 image-gen 的「旧版本实例占路由、重启清内存」不同：这里两个不同插件在配置里都被设为启用，每次重启都会重新双注册、重新撞车；配置没改，重启必然复现。需在配置层解决（禁用/卸载其一，或改源码把其中一个的 namespace 常量改成独立名字，但改第三方插件升级会丢）。

## 处理（用户决策）
用户选择保留 `dsh-connect-workbuddy`，把另一个直接卸载。执行 `plugin_manager remove_bundle target=dsh-workbuddy-bridge`：
- `changed: true`、`application: applied`、`warnings: []`。
- pnpm 卸载 `dsh-workbuddy-bridge@0.6.0` `exitCode: 0`，锁文件通过供应链策略校验（531 entries），依赖同步完成。

## 验证结果
- `list_bundles`：已无 `dsh-workbuddy-bridge`，`dsh-connect-workbuddy` 仍在。
- `C:\dsh-home\profiles\desktop\package.json` 已无 `dsh-workbuddy-bridge` 引用。
- 扫描 node_modules 全部 `*.js`：`settings.workbuddy` 只剩 `dsh-connect-workbuddy/lib/client.js` 一处注册（16116、17756）。
- 提示：client 插件热加载，但该报错在页面初始化时抛出，需新开会话或刷新页面重新同步后报错才彻底消失。

## 关联
- `93666bb8-b963-47e0-abeb-70415e35404e`：dsh-image-gen 重复 webserver 路由——同为运行时注册表同名冲突，资源类型不同（route vs locale namespace）。
- `fc80f54d-7926-47f8-873b-645cfa2ddced`：dsh-connect-workbuddy 的 turing-sdk 缺失诊断——同一插件的另一类报错。
