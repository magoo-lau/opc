# Vue3 编码规范

## 基本原则

- 使用 Vue 3 Composition API + `<script setup>` 语法
- 使用 TypeScript（strict mode）
- 使用 Vite 作为构建工具
- 使用 ESLint + Prettier 进行代码格式化和静态检查

## 命名规范

| 类型 | 规则 | 示例 |
|------|------|------|
| 组件文件名 | PascalCase | `UserProfile.vue`、`SearchBar.vue` |
| 注册组件名 | PascalCase | `<UserProfile />` |
| composables | use 前缀 | `useAuth`、`useUser`、`usePagination` |
| ref / reactive 变量 | camelCase | `userName`、`totalCount` |
| 事件名 | kebab-case | `@item-click`、`@update-data` |
| 类型文件 | camelCase | `user.ts`、`order.ts` |
| 类型/接口 | PascalCase | `UserInfo`、`OrderListParams` |
| 常量 | UPPER_SNAKE_CASE | `MAX_COUNT`、`API_BASE_URL` |

## SFC 结构顺序

每个 `.vue` 文件严格遵循以下顺序：

```vue
<template>
  <!-- 模板内容 -->
</template>

<script setup lang="ts">
// 逻辑内容
</script>

<style scoped>
/* 样式内容 */
</style>
```

禁止出现 `<style>` 不加 `scoped` 的情况（全局样式统一放在 `src/styles/` 中）。

## Composition API 规范

### script setup 语法

所有组件使用 `<script setup lang="ts">`：

```vue
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import type { UserInfo } from '@/types/user'

// Props
const props = defineProps<{
  title: string
  count?: number
}>()

// 带默认值的 Props
const props = withDefaults(defineProps<{
  title: string
  count?: number
}>(), {
  count: 0
})

// Emits
const emit = defineEmits<{
  (e: 'update', value: string): void
  (e: 'delete', id: number): void
}>()

// 响应式数据
const list = ref<UserInfo[]>([])
const loading = ref(false)

// 计算属性
const hasData = computed(() => list.value.length > 0)

// 方法
function fetchData() {
  loading.value = true
  // ...
}

// 生命周期
onMounted(() => {
  fetchData()
})
</script>
```

### ref vs reactive

- **ref** 用于基本类型和需要重新赋值的引用类型
- **reactive** 用于不需要重新赋值的复杂对象

```ts
// ref - 基本类型
const count = ref(0)
const name = ref('')
const list = ref<UserInfo[]>([]) // 需要整体替换时用 ref

// reactive - 表单对象等固定结构
const form = reactive({
  username: '',
  password: ''
})
```

### composables 命名和结构

所有 composable 函数以 `use` 开头，放在 `src/composables/` 目录：

```ts
// composables/useAuth.ts
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useUserStore } from '@/stores/user'
import { loginApi } from '@/api/user'
import type { LoginParams } from '@/types/user'

export function useAuth() {
  const router = useRouter()
  const userStore = useUserStore()
  const loading = ref(false)

  const isLoggedIn = computed(() => !!userStore.token)

  async function login(params: LoginParams) {
    loading.value = true
    try {
      const res = await loginApi(params)
      userStore.setToken(res.data.token)
      router.push({ name: 'Home' })
    } finally {
      loading.value = false
    }
  }

  function logout() {
    userStore.clearUser()
    router.push({ name: 'Login' })
  }

  return { loading, isLoggedIn, login, logout }
}
```

## Props 与 Emits

### defineProps 使用 TypeScript 泛型

```ts
// 正确 - 使用 TypeScript 类型定义
const props = defineProps<{
  title: string
  items: UserItem[]
  disabled?: boolean
}>()

// 带默认值
const props = withDefaults(defineProps<{
  title: string
  items?: UserItem[]
  disabled?: boolean
}>(), {
  items: () => [],
  disabled: false
})
```

### defineEmits 使用类型声明

```ts
// 正确
const emit = defineEmits<{
  (e: 'change', value: string): void
  (e: 'delete', id: number): void
}>()

// 使用
emit('change', 'new value')
```

## 状态管理

使用 Pinia 替代 Vuex：

```ts
// stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import type { UserInfo } from '@/types/user'

export const useUserStore = defineStore('user', () => {
  // state
  const token = ref('')
  const userInfo = ref<UserInfo | null>(null)

  // getters
  const isLoggedIn = computed(() => !!token.value)
  const permissions = computed(() => userInfo.value?.permissions ?? [])

  // actions
  function setToken(newToken: string) {
    token.value = newToken
    localStorage.setItem('APP_USER_TOKEN', newToken)
  }

  function clearUser() {
    token.value = ''
    userInfo.value = null
    localStorage.removeItem('APP_USER_TOKEN')
  }

  return { token, userInfo, isLoggedIn, permissions, setToken, clearUser }
})
```

## 组件通信

- **父子组件**：props / emits（标准方式）
- **跨层级组件**：provide / inject
- **全局状态**：Pinia store

### provide / inject 使用示例

```ts
// 父组件 provide
import { provide, ref } from 'vue'

const theme = ref('light')
provide('theme', theme)

// 子组件 inject
import { inject, type Ref } from 'vue'

const theme = inject<Ref<string>>('theme', ref('light'))
```

## defineExpose

仅在需要父组件通过 ref 调用子组件方法时使用，仅暴露必要方法：

```vue
<script setup lang="ts">
function resetForm() {
  // ...
}

function validate() {
  // ...
  return true
}

// 仅暴露必要方法
defineExpose({ resetForm, validate })
</script>
```

## TypeScript 要求

- 开启 strict mode（`tsconfig.json` 中 `"strict": true`）
- 所有 API 响应数据定义类型
- Props 和 Emits 使用类型声明
- composables 返回值有明确类型推导
- 禁止使用 `any`，特殊情况使用 `unknown` 并添加注释说明

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  }
}
```

## 代码格式化

- 使用 ESLint + Prettier
- 缩进：2 个空格
- 字符串：优先使用单引号
- 行宽：100 字符

```json
// .prettierrc 示例
{
  "semi": false,
  "singleQuote": true,
  "printWidth": 100,
  "trailingComma": "all",
  "arrowParens": "always"
}
```
