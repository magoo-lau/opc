# Vue3 设计规范

## Composition API 设计原则

### composable 函数职责单一

每个 composable 函数只负责一个关注点：

```ts
// 正确 - 职责清晰
// composables/useAuth.ts - 只管认证
export function useAuth() {
  const isLoggedIn = computed(() => !!userStore.token)
  function login() { /* ... */ }
  function logout() { /* ... */ }
  return { isLoggedIn, login, logout }
}

// composables/usePagination.ts - 只管分页
export function usePagination(defaultPageSize = 20) {
  const page = ref(1)
  const pageSize = ref(defaultPageSize)
  function handlePageChange(newPage: number) { page.value = newPage }
  return { page, pageSize, handlePageChange }
}

// 错误 - 一个函数管太多
export function useEverything() {
  // 认证 + 分页 + 表单 + 列表请求...
}
```

### composable 返回值规范

- 返回 ref / computed / function
- 命名清晰，避免使用 data、result 等泛化名称
- 返回的对象使用解构

```ts
// 正确
export function useUserList() {
  const users = ref<UserInfo[]>([])
  const loading = ref(false)
  const total = ref(0)

  async function fetchList() { /* ... */ }

  return { users, loading, total, fetchList }
}

// 在组件中使用
const { users, loading, total, fetchList } = useUserList()
```

## 响应式设计原则

### ref 用于基本类型

```ts
const count = ref(0)
const name = ref('')
const isActive = ref(false)
```

### ref 用于需要整体替换的数组

```ts
const list = ref<UserInfo[]>([])
// 需要整体替换时用 ref
list.value = newList
```

### reactive 用于固定结构的对象

```ts
// 表单对象 - 结构固定，不需要整体替换
const form = reactive({
  username: '',
  password: '',
  remember: false
})

// 重置表单使用 Object.assign
Object.assign(form, { username: '', password: '', remember: false })
```

### 禁止解构 reactive

```ts
const state = reactive({ count: 0, name: '' })

// 错误 - 丢失响应性
const { count, name } = state

// 正确 - 直接使用 state.count
// 或使用 toRefs
const { count, name } = toRefs(state)
```

## 组件设计

### defineExpose 仅暴露必要方法

```vue
<script setup lang="ts">
// 内部状态不需要暴露
const form = reactive({ name: '', age: 0 })
const formRef = ref()

// 仅暴露父组件需要调用的方法
function resetForm() {
  Object.assign(form, { name: '', age: 0 })
}

async function validate(): Promise<boolean> {
  return formRef.value?.validate() ?? false
}

defineExpose({ resetForm, validate })
</script>
```

### 组件拆分原则

- 超过 200 行的组件考虑拆分
- 抽离可复用逻辑为 composable
- 抽离独立 UI 块为子组件
- 页面组件只负责组合 composable 和子组件

```vue
<!-- UserList.vue - 页面组件 -->
<script setup lang="ts">
import UserTable from './components/UserTable.vue'
import UserForm from './components/UserForm.vue'
import { useUserList } from './composables/useUserList'

const { users, loading, fetchList } = useUserList()
</script>

<template>
  <div class="user-list">
    <UserForm @submit="fetchList" />
    <UserTable :data="users" :loading="loading" />
  </div>
</template>
```

## 路由设计（Vue Router 4）

### 命名路由

所有路由必须有 name 属性：

```ts
// router/index.ts
import type { RouteRecordRaw } from 'vue-router'

const routes: RouteRecordRaw[] = [
  {
    path: '/login',
    name: 'Login',
    component: () => import('@/views/login/index.vue')
  },
  {
    path: '/user',
    name: 'UserList',
    component: () => import('@/views/user/list.vue'),
    meta: { title: '用户管理', requiresAuth: true }
  },
  {
    path: '/user/:id',
    name: 'UserDetail',
    component: () => import('@/views/user/detail.vue'),
    meta: { title: '用户详情', requiresAuth: true }
  }
]
```

### 动态路由

根据权限动态添加路由：

```ts
// router/modules/admin.ts
export const adminRoutes: RouteRecordRaw[] = [
  {
    path: '/admin',
    name: 'AdminLayout',
    component: () => import('@/layouts/AdminLayout.vue'),
    meta: { requiresAuth: true },
    children: [
      {
        path: 'dashboard',
        name: 'AdminDashboard',
        component: () => import('@/views/admin/dashboard.vue')
      }
    ]
  }
]
```

### 路由守卫

```ts
// router/guards.ts
import type { Router } from 'vue-router'
import { useUserStore } from '@/stores/user'

export function setupRouterGuards(router: Router) {
  router.beforeEach((to, from) => {
    const userStore = useUserStore()

    if (to.meta.requiresAuth && !userStore.isLoggedIn) {
      return { name: 'Login', query: { redirect: to.fullPath } }
    }

    if (to.name === 'Login' && userStore.isLoggedIn) {
      return { name: 'Home' }
    }
  })
}
```

## 状态管理（Pinia）

### Store 按功能模块拆分

```ts
// stores/user.ts
export const useUserStore = defineStore('user', () => { /* ... */ })

// stores/app.ts
export const useAppStore = defineStore('app', () => { /* ... */ })

// stores/permission.ts
export const usePermissionStore = defineStore('permission', () => { /* ... */ })
```

### Store 设计规范

- Store 内部使用 ref / computed / function（Setup Store 风格）
- 异步操作放在 Store 内的函数中
- 不要在 Store 中存放组件私有状态
- 不要在 Store 中直接操作 DOM

```ts
// stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { getUserInfoApi } from '@/api/user'
import type { UserInfo } from '@/types/user'

export const useUserStore = defineStore('user', () => {
  // state
  const token = ref('')
  const userInfo = ref<UserInfo | null>(null)

  // getters
  const isLoggedIn = computed(() => !!token.value)
  const permissions = computed(() => userInfo.value?.permissions ?? [])
  const hasPermission = computed(() => {
    return (permission: string) => permissions.value.includes(permission)
  })

  // actions
  async function fetchUserInfo() {
    const res = await getUserInfoApi()
    userInfo.value = res.data
  }

  function setToken(newToken: string) {
    token.value = newToken
  }

  function clearUser() {
    token.value = ''
    userInfo.value = null
  }

  return { token, userInfo, isLoggedIn, permissions, hasPermission, fetchUserInfo, setToken, clearUser }
})
```
