# API 导入风格 — 示例

**Good**

```ts
import { authApi } from '@/api/modules/auth'
import { deviceApi } from '@/api/modules/device'

authApi.login(params)
deviceApi.getDeviceList()
```

**Bad — 从聚合入口导入**

```ts
import { authApi, deviceApi } from '@/api'

authApi.login(params)
deviceApi.getDeviceList()
```
