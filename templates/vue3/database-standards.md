# Vue3 前端数据规范

## API 请求

### 统一使用 axios

通过 axios 实例封装所有请求，统一处理请求拦截和响应拦截。

```ts
// utils/request.ts
import axios from 'axios'
import type { AxiosResponse } from 'axios'
import { useUserStore } from '@/stores/user'
import { ElMessage } from 'element-plus'
import router from '@/router'

const service = axios.create({
  baseURL: import.meta.env.VITE_BASE_API,
  timeout: 15000
})

// 请求拦截器
service.interceptors.request.use(
  config => {
    const userStore = useUserStore()
    if (userStore.token) {
      config.headers['Authorization'] = `Bearer ${userStore.token}`
    }
    return config
  },
  error => Promise.reject(error)
)

// 响应拦截器
service.interceptors.response.use(
  (response: AxiosResponse<ApiResponse>) => {
    const res = response.data
    if (res.code !== 200) {
      ElMessage.error(res.message || '请求失败')
      if (res.code === 401) {
        const userStore = useUserStore()
        userStore.clearUser()
        router.push({ name: 'Login' })
      }
      return Promise.reject(new Error(res.message || '请求失败'))
    }
    return res
  },
  error => {
    ElMessage.error(error.message || '网络异常')
    return Promise.reject(error)
  }
)

export default service
```

### 统一类型定义

```ts
// types/api.ts

/** 接口通用响应结构 */
export interface ApiResponse<T = unknown> {
  code: number
  message: string
  data: T
}

/** 分页请求参数 */
export interface PageParams {
  page: number
  pageSize: number
}

/** 分页响应数据 */
export interface PageResult<T> {
  list: T[]
  total: number
  page: number
  pageSize: number
}
```

### API 模块化

按业务模块组织 API 文件，返回值标注类型：

```ts
// api/user.ts
import request from '@/utils/request'
import type { ApiResponse, PageParams, PageResult } from '@/types/api'
import type { UserInfo, LoginParams, LoginResult } from '@/types/user'

export function login(data: LoginParams) {
  return request.post<ApiResponse<LoginResult>>('/user/login', data)
}

export function getUserInfo() {
  return request.get<ApiResponse<UserInfo>>('/user/info')
}

export function getUserList(params: PageParams) {
  return request.get<ApiResponse<PageResult<UserInfo>>>('/user/list', { params })
}
```

## TanStack Query（Vue Query）使用规范

### 为什么使用 Vue Query

- 自动管理服务端状态的请求、缓存、失效和更新
- 避免手动管理 loading / error / data 状态
- 内置缓存和去重，减少不必要的请求
- 支持轮询、预取、乐观更新等高级功能

### 基本使用

```ts
// composables/useUserList.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/vue-query'
import { getUserList } from '@/api/user'
import type { PageParams } from '@/types/api'
import type { Ref } from 'vue'

export function useUserList(params: Ref<PageParams>) {
  return useQuery({
    queryKey: computed(() => ['userList', params.value]),
    queryFn: () => getUserList(params.value)
  })
}
```

### Mutation 使用

```ts
// composables/useUserMutations.ts
import { useMutation, useQueryClient } from '@tanstack/vue-query'
import { createUser, updateUser, deleteUser } from '@/api/user'

export function useCreateUser() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: createUser,
    onSuccess: () => {
      // 创建成功后使列表缓存失效
      queryClient.invalidateQueries({ queryKey: ['userList'] })
    }
  })
}

export function useDeleteUser() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: deleteUser,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['userList'] })
    }
  })
}
```

### 缓存和失效策略

```ts
// 在组件中使用
const { data, isLoading, error } = useQuery({
  queryKey: ['userList', params],
  queryFn: () => getUserList(params),
  staleTime: 5 * 60 * 1000,      // 5 分钟内视为新鲜数据，不重新请求
  gcTime: 30 * 60 * 1000,         // 30 分钟后清理缓存
  refetchOnWindowFocus: false      // 窗口聚焦时不自动刷新
})
```

### QueryClient 配置

```ts
// main.ts
import { QueryClient, VueQueryPlugin } from '@tanstack/vue-query'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,
      gcTime: 30 * 60 * 1000,
      refetchOnWindowFocus: false,
      retry: 1
    }
  }
})

app.use(VueQueryPlugin, { queryClient })
```

## 响应数据结构统一

后端接口响应格式：

```json
{
  "code": 200,
  "message": "操作成功",
  "data": {}
}
```

| code | 含义 | 前端处理 |
|------|------|----------|
| 200 | 成功 | 正常处理 |
| 400 | 参数错误 | 提示错误信息 |
| 401 | 未授权 | 清除用户状态，跳转登录页 |
| 403 | 无权限 | 提示无权限 |
| 500 | 服务器错误 | 提示系统异常 |

## 数据格式化

数据格式化在前端完成，统一在工具函数中处理：

```ts
// utils/format.ts

/** 格式化金额（分 → 元） */
export function formatAmount(amount: number): string {
  return (amount / 100).toFixed(2)
}

/** 格式化日期 */
export function formatDate(
  value: string | number | Date,
  fmt = 'YYYY-MM-DD HH:mm:ss'
): string {
  // 使用 dayjs 实现
}

/** 格式化手机号（中间四位隐藏） */
export function formatPhone(phone: string): string {
  return phone.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2')
}
```

## 分页参数标准化

所有分页接口统一使用以下参数：

```ts
// 请求参数
interface PageParams {
  page: number       // 当前页码，从 1 开始
  pageSize: number   // 每页条数
}

// 响应数据
interface PageResult<T> {
  list: T[]          // 当前页数据
  total: number      // 总条数
  page: number       // 当前页码
  pageSize: number   // 每页条数
}
```

## 本地存储规范

封装 `localStorage` / `sessionStorage` 操作，统一处理序列化和过期时间：

```ts
// utils/storage.ts

interface StorageData<T> {
  value: T
  time: number
  expire: number | null
}

export function setStorage<T>(key: string, value: T, expire?: number): void {
  const data: StorageData<T> = {
    value,
    time: Date.now(),
    expire: expire ? expire * 1000 : null
  }
  localStorage.setItem(key, JSON.stringify(data))
}

export function getStorage<T>(key: string): T | null {
  const item = localStorage.getItem(key)
  if (!item) return null

  const data: StorageData<T> = JSON.parse(item)
  if (data.expire && Date.now() - data.time > data.expire) {
    localStorage.removeItem(key)
    return null
  }
  return data.value
}

export function removeStorage(key: string): void {
  localStorage.removeItem(key)
}
```

### 键名命名规范

- 使用前缀避免冲突：`APP_模块_名称`
- 示例：`APP_USER_TOKEN`、`APP_CART_LIST`

## 错误处理

- 网络错误：统一在响应拦截器中提示
- 业务错误：根据 code 在拦截器中处理通用错误，特殊错误在组件中处理
- 表单验证：前端完成基础校验后再提交
- 禁止在组件中直接使用 `axios`，必须通过 `@/api/` 模块调用
