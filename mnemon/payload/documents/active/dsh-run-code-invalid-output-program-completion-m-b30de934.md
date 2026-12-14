---
id: "b30de934-1b0b-41b0-aa9a-75f76272e54b"
title: "DSH run_code 报错 invalid-output: program completion must be lossless JSON —— 复现结论与修法（2026-12-12）"
description: "实测确认 run_code 返回值中 undefined/NaN/Infinity/Map/Set/Buffer/Response/BigInt 会触发 invalid-output 报错，JSON.stringify 不能净化；给出 toJSON 净化函数、速用版与避免原样重试的操作建议。"
status: "active"
created_at: "2026-12-12T01:54:09.694Z"
updated_at: "2026-12-12T01:54:09.694Z"
content_hash: "efa1bfffbddfbb99321fe6c9ff5a4b42136b729ea00c65d0f5fcc20d25117980"
source_paths:
  []
session_ids:
  - "mnemon-run-v1-aa14355c-da56-4901-a5d6-6c56ee6d520d"
memory_body_ids:
  []
---

# DSH run_code 报错 `invalid-output: program completion must be lossless JSON` —— 复现结论与修法（2026-12-12）

## 现象
在 DSH（DeepSeek Harness）里跑 `run_code` 程序，报：

```
Error: code run failed (invalid-output): program completion must be lossless JSON
File sandbox: danger-full-access.
```

典型场景：修复/排查类任务里，同一段程序被反复重试，报错以「高频连续」的形式出现在思考轨迹中（实测一次会话里同一报错出现 8 次）。报错发生在**程序收尾把 `return` 值序列化**的阶段，不是业务逻辑错误。

## 根因（实测复现，非推测）
运行时的 completion 序列化器要求返回值是**无损 JSON**。以下形态实测必报该错：

| 返回中出现 | 实测 |
|---|---|
| 对象属性或数组元素里的 `undefined` | ❌ invalid-output |
| `NaN` / `Infinity` | ❌ invalid-output |
| `Map`（嵌套在返回对象里）/ `Set` / `Buffer` / `Response` | ❌ invalid-output |
| `BigInt` | 同类问题（会被拒） |
| `Date`、函数值、`null` 属性、空数组 | ✅ 通过 |

注意两个易踩点：
1. `JSON.stringify()` **不能当净化手段**——它会把 `undefined` 静默丢弃、把 `NaN` 转成 `null`，结果"看起来合法"但已不是原值，该约束仍然生效。
2. 复现最小例：`return { a: String(x?.y ?? undefined) }` 或 `const arr=[1,undefined,3]; return { arr }` 都会触发；而 `return { len: arr.length }` 不会。

## 修法
返回前统一过一层净化，只留纯 JSON 值：

```ts
const toJSON = <T>(v: T): T => {
  if (v === undefined) return null as any
  if (typeof v === "number" && !Number.isFinite(v)) return null as any
  if (typeof v === "bigint") return String(v) as any
  if (v === null || typeof v !== "object") return v
  if (v instanceof Date) return v.toISOString() as any
  if (v instanceof Map) return toJSON(Object.fromEntries(v))
  if (v instanceof Set) return toJSON([...v])
  if (Array.isArray(v)) return v.map(toJSON) as any
  if (typeof (v as any).toJSON === "function") { try { return toJSON((v as any).toJSON()) } catch {} }
  if (v instanceof Buffer) return (v as any).toString("base64") as any
  const out: any = {}
  for (const [k, x] of Object.entries(v as any)) out[k] = toJSON(x)
  return out
}
return toJSON({ name: data.name, desc: data.desc, files, total })
```

速用版（只挡最常见坑）：

```ts
const safe = (v: any) => v === undefined ? null
  : (typeof v === "number" && !Number.isFinite(v)) ? null
  : typeof v === "bigint" ? String(v)
  : v
return { name: safe(data.name), total: safe(n) }
```

## 操作建议
- 失败后**不要原样重试**：先判断返回对象里有没有 `undefined` / 非有限数 / Map·Set·Buffer·Response，加 `toJSON` 再跑；否则会连踢同一堵墙。
- 只执行命令、不需回传结构的程序，**只 `console.log` 一句话、不 `return` 对象**最省心。
- 取工具结果字段时优先 `String(x?.stdout?.text ?? "")` 这类"必得字符串"的写法，避免 `?? undefined` 兜底把 `undefined` 带进返回对象。

## 证据来源
- 会话事件流（zstd 压缩的 jsonl，解压后 934 行事件，同一报错 8 次）：`C:\dsh-home\sessions\--C-agents-Claw-~9ED8~8BA4~5DE5~4F5C~533A--\session-6444e9dd-3a08-4092-80a0-b4a04620750d\session.v4.jsonl.zstd`。
- 失败程序特征：`ops_stat`/`ops_glob`/`ops_grep` 的结果被直接拼进 `return { ... }`，或使用 `?? undefined` 兜底。
- 本次会话内用最小探针对上表每种形态逐一实测（undefined 属性/数组元素、NaN/Infinity、Map、Buffer、Response 均复现；Date/函数/null/空数组通过）。
- DSH 的 PTC 运行时源码位于 `C:\dsh\resources\app.asar\dsh\node_modules\@deepseek-ai\dsh-ptc-runtime-node\lib\process.js`，但 asar 是虚拟目录，独立 worker 无法读取成员，故结论以行为实测为准。

## 相关
- 编码类乱码排查可参考文档 `59d61c9a-e047-47b1-a815-99f44ecfc774`、`180dd755-8b76-4bc6-9e86-96dd2cc77091`（同为 DSH 环境下的现象辨析方法）。
