---
id: "46b93bd6-0c34-40c1-a0fb-5ec1d9323f74"
title: "DSH NodeJS 诊断 fetch accessor 与 billion-context 共存处理"
description: "experimental-inspector 跳过 globalThis.fetch 抓包的根因、影响范围及 desktop profile 的 captureFetch 配置方法。"
status: "active"
created_at: "2026-12-10T05:12:43.150Z"
updated_at: "2026-12-10T05:12:43.150Z"
content_hash: "66e06affa69b0b86ac7437fc537debcec39aad2aba89b1842cde86b810ad69cb"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-6c7e55fd-21e0-46d2-92b5-df48380c7a31"
memory_body_ids:
  []
---

# DSH NodeJS 诊断 fetch accessor 与 billion-context 共存处理

## 现象与根因
日志：`inspector: globalThis.fetch is an accessor and cannot be observed safely`。

`@deepseek-ai/dsh-experimental-inspector-profile` 加载的 `@deepseek-ai/dsh-experimental-inspector` 试图观测 Host 的 `globalThis.fetch`，但该属性由 billion-context 原生拦截器实现为 accessor。诊断组件为避免触发 getter 或改变行为而安全跳过，不是 fetch 请求本身失败。

## 影响范围
仅 Host fetch 流量抓包不可用；CDP/DevTools、开发者工具其他组件和 Billion Context 计费仍可用。无需修改业务请求代码或全局 fetch。

## 处理
当前 desktop profile 的 `C:/dsh-home/profiles/desktop/cordis.patch.yml` 尚无 experimental-inspector 覆盖条目。可追加：

```yaml
- id: experimental-inspector
  config:
    captureFetch: false
```

若已有该组件条目，只在原 config 中加入 `captureFetch: false`。config 按整个对象替换，须保留已有端口等设置；若全局或启动覆盖也提供最终 config，同样须包含此字段。修改后完全退出并重启 DSH Desktop，仅刷新页面不够。

如确实需要 Host fetch 抓包，则需等待 inspector 支持 accessor 或调整相关组件实现；不能靠强行包装全局 fetch 作为安全修复。

## 证据
本机兼容说明：`C:/dsh-home/profiles/desktop/node_modules/dsh-cost-meter/docs/billion-context-billing.md`，其中「与 NodeJS 诊断共存」明确记录此冲突及上述配置。

2026-12-10 排查仅完成定位，未修改配置、未重启。
