# 类型导出 — 示例

**定义处 — 直接导出**

```ts
// api/types/auth.ts
export interface LoginResult {
    accessToken: string
    refreshToken: string
}

export interface UserProfile {
    id: number
    username: string
}
```

**消费方 — 从定义文件导入**

```ts
// Good
import type { LoginResult, UserProfile } from '@/api/types/auth'

// Bad — 经由聚合入口
import type { LoginResult, UserProfile } from '@/api'
```

**模块转发上游类型 — 指向具体文件**

```ts
// Good
export type { DeviceStats, PondSummary } from './types/device'

// Bad — 指向目录或聚合入口
export type { DeviceStats, PondSummary } from './types'
```

类型的 `export` 与 `export type` 必须分开书写，不把类型混进值导出的花括号里。
