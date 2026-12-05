---
name: import-rules
description: 规范 TypeScript / Vue 项目中的模块导入方式，包括路径别名优先、禁止桶导入（barrel import）、类型导入分离、导入排序以及 API 模块的导入风格。在编写或修改任何 .ts / .vue 文件的 import 语句时自动应用。
---

# 导入规则

## 一、路径别名优先

项目已配置 `@/*` → `src/*`。当路径可用别名表达时，**必须使用别名**，禁止出现层级过深的相对路径。

> 同目录或仅一级父级（`./`、`../`）的引用允许使用相对路径。

示例见 [alias-path.md](references/alias-path.md)

---

## 二、禁止桶导入（Barrel Import）

项目禁止桶导出，因此也不存在桶入口。所有导入都指向具体定义文件：

```ts
// Good
import { executeCommand } from '@/utils/execute-command'
import type { LoginResult } from '@/api/types/auth'

// Bad
import { executeCommand } from '@/utils'
import type { LoginResult } from '@/api'
```

不要从目录、`index.ts` 或任何聚合文件导入。

---

## 三、类型导入分离

值导入与类型导入必须分开书写，使用独立的 `import type` 语句。

示例见 [type-import.md](references/type-import.md)

---

## 四、导入排序

按以下三层顺序排列，层与层之间用**空行**分隔：

1. **第三方包**
2. **内部模块**（别名路径 `@/` 或相对路径）
3. **类型导入**（`import type`）

示例见 [import-order.md](references/import-order.md)

---

## 五、API 导入风格

API 模块从具体文件导入，保留命名空间对象调用：

```ts
import { authApi } from '@/api/modules/auth'
import { deviceApi } from '@/api/modules/device'

authApi.login(params)
deviceApi.getDeviceList()
```

不要从 `@/api` 这类聚合入口导入。

示例见 [api-import.md](references/api-import.md)
