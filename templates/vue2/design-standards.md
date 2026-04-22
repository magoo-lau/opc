# Vue2 设计规范

## 组件设计原则

### 单一职责

每个组件只负责一个功能点。如果一个组件超过 300 行，考虑拆分。

```js
// 不好的做法 - 一个组件包含列表、表单、详情
export default {
  name: 'UserManager',
  data() {
    return {
      list: [],
      formData: {},
      detailData: {}
    }
  }
}

// 好的做法 - 拆分为独立组件
// UserList.vue - 用户列表
// UserForm.vue - 用户新增/编辑表单
// UserDetail.vue - 用户详情
```

### Props Down, Events Up

- 父组件通过 props 向子组件传递数据
- 子组件通过 $emit 向父组件发送事件
- 禁止直接修改 props

```vue
<!-- 父组件 -->
<template>
  <UserForm :user="currentUser" @save="handleSave" @cancel="handleCancel" />
</template>
```

```vue
<!-- 子组件 UserForm.vue -->
<script>
export default {
  props: {
    user: {
      type: Object,
      default: () => ({})
    }
  },
  methods: {
    handleSubmit() {
      // 不要直接修改 this.user，使用本地副本
      this.$emit('save', { ...this.localForm })
    }
  }
}
</script>
```

## 全局组件 vs 局部组件

### 全局组件

在 `main.js` 中注册，适用于跨多个页面高频复用的基础组件：

- 通用按钮、输入框、弹窗等基础 UI 组件
- 项目级封装的业务通用组件

```js
// main.js
import Button from '@/components/common/Button.vue'
import Dialog from '@/components/common/Dialog.vue'

Vue.component('AppButton', Button)
Vue.component('AppDialog', Dialog)
```

### 局部组件

在组件内通过 `components` 选项注册，适用于：

- 仅在特定页面使用的组件
- 与父组件强耦合的子组件

```js
export default {
  components: {
    UserCard,
    OrderList
  }
}
```

### 判断标准

| 条件 | 注册方式 |
|------|----------|
| 3 个以上页面使用 | 全局组件 |
| 仅 1-2 个页面使用 | 局部组件 |
| 基础 UI 类型（按钮、弹窗） | 全局组件 |
| 业务逻辑相关 | 局部组件 |

## Mixin 使用规范

### 适用场景

- 多个组件共享相同的数据获取逻辑
- 多个组件共享相同的表单验证规则
- 多个组件共享相同的分页逻辑

### 使用约束

- mixin 中不定义 `data`，改为提供方法让组件自行调用
- mixin 中定义的属性和方法必须添加前缀，避免命名冲突
- 优先使用工具函数替代 mixin
- 一个组件最多使用 2 个 mixin

```js
// mixins/pagination.js - 正确用法
export default {
  data() {
    return {
      pagination_page: 1,
      pagination_pageSize: 20,
      pagination_total: 0
    }
  },
  methods: {
    pagination_handleChange(page) {
      this.pagination_page = page
      this.$emit('fetch')
    }
  }
}
```

### 禁止事项

- 不要用 mixin 共享模板
- 不要用 mixin 修改组件生命周期钩子的行为
- 如果 mixin 超过 50 行，考虑抽成独立组件或工具函数

## 路由设计

### 命名路由

所有路由必须有 `name` 属性，使用 PascalCase：

```js
const routes = [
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

### 路由守卫

```js
// router/index.js
router.beforeEach((to, from, next) => {
  const token = localStorage.getItem('APP_USER_TOKEN')

  if (to.meta.requiresAuth && !token) {
    next({ name: 'Login', query: { redirect: to.fullPath } })
    return
  }

  // 已登录用户访问登录页，重定向到首页
  if (to.name === 'Login' && token) {
    next({ name: 'Home' })
    return
  }

  next()
})
```

### 路由懒加载

所有页面组件使用动态 import 实现懒加载：

```js
component: () => import('@/views/user/list.vue')
```

## 权限控制

### 路由级权限

通过路由 `meta` 字段配置权限标识，在全局守卫中判断：

```js
{
  path: '/admin',
  name: 'AdminDashboard',
  component: () => import('@/views/admin/dashboard.vue'),
  meta: {
    requiresAuth: true,
    permission: 'admin:dashboard:view'
  }
}
```

```js
// router/guards.js
router.beforeEach((to, from, next) => {
  const userStore = store.state.user
  const requiredPermission = to.meta.permission

  if (requiredPermission && !userStore.permissions.includes(requiredPermission)) {
    next({ name: 'Forbidden' })
    return
  }

  next()
})
```

### 按钮级权限

通过自定义指令控制按钮显示/隐藏：

```js
// directives/permission.js
export default {
  inserted(el, binding) {
    const { value } = binding
    const permissions = store.state.user.permissions

    if (value && !permissions.includes(value)) {
      el.parentNode && el.parentNode.removeChild(el)
    }
  }
}
```

```vue
<template>
  <el-button v-permission="'user:create'">新增用户</el-button>
  <el-button v-permission="'user:delete'">删除用户</el-button>
</template>
```

### 权限数据存储

```js
// store/modules/user.js
const state = {
  token: '',
  userInfo: null,
  permissions: []  // 权限标识列表
}

const mutations = {
  SET_PERMISSIONS(state, permissions) {
    state.permissions = permissions
  }
}
```
