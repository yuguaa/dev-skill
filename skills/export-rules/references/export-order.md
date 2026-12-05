# 导出排序 — 示例

**Good**

```ts
export const REQUIRE_VERIFY_KEY: InjectionKey<RequireVerifyFn> = Symbol('requireVerify')

export function useDevicePassword() {
    // ...
}

export type RequireVerifyFn = (action: () => void) => void
```

**Bad**

```ts
export type RequireVerifyFn = (action: () => void) => void
export function useDevicePassword() {
    // ...
}
export const REQUIRE_VERIFY_KEY: InjectionKey<RequireVerifyFn> = Symbol('requireVerify')
```

项目禁止桶导出，因此不存在桶文件的再导出排序。所有导出都在定义文件里按上面的顺序排列。
