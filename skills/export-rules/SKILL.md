---
name: export-rules
description: 规范 TypeScript / Vue 项目的模块导出方式：命名导出优先、禁止桶导出（barrel export）、类型导出分离、export default 受限、导出排序。在编写或修改任何 .ts / .vue 文件的 import / export 语句时自动应用。
---

# 导出规则

## 一、命名导出优先

模块对外暴露的函数、常量、对象等，**必须使用命名导出**，禁止无理由使用 `export default`。

示例见 [named-export.md](references/named-export.md)

---

## 二、禁止桶导出（Barrel Export）

禁止通过 `index.ts` 或任何聚合文件做转发再导出：

- 禁止 `export * from './file'`
- 禁止 `export * as xxx from './file'`
- 禁止 `export { a, b } from './file'` 这类值导出的纯转发（类型转发见第三节）
- 禁止为了“统一入口”新增 `index.ts`

消费方直接从定义文件导入：

```ts
// Good
import { executeCommand } from '@/utils/execute-command'
import type { LoginResult } from '@/api/types/auth'

// Bad
import { executeCommand } from '@/utils'
import type { LoginResult } from '@/api'
```

目录里不要用 `index.ts` 作为入口。模块文件用有语义的文件名（如 `request/client.ts`、`config/app-config.ts`）；包对外入口由 `package.json` 的 `exports` 指向具体文件。

桶导出会让依赖关系不可见、制造循环依赖、拖慢构建与冷启动、削弱 tree-shaking，并把“改一个文件”放大成“影响整层”。

---

## 三、类型导出

类型定义在定义文件直接导出。需要复用时从定义文件导入，不从目录或聚合文件再导出。

模块转发上游类型时，`export type { ... } from` 必须指向具体定义文件：

```ts
// Good
export type { LoginResult, UserProfile } from './types/auth'

// Bad
export type { LoginResult, UserProfile } from './types'
```

示例见 [type-export.md](references/type-export.md)

---

## 四、export default 受限使用

`export default` **仅限**以下场景使用：

- 模块单例实例（如封装后的请求实例、日志实例）
- 应用配置对象
- 路由定义（`*.route.ts`）
- 应用工厂函数（如 `createApp`）

除上述场景外，一律使用命名导出。

示例见 [default-export.md](references/default-export.md)

---

## 五、导出排序

同一文件中包含多种导出时，按以下顺序排列，组与组之间用**空行**分隔：

1. **常量 / 变量导出**
2. **函数导出**
3. **类型导出**（`export type` / `export interface`）

示例见 [export-order.md](references/export-order.md)
