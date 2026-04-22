# Vue2 前端数据规范

## API 请求

### 统一使用 axios

通过 axios 实例封装所有请求，统一处理请求拦截和响应拦截。

```js
// utils/request.js
import axios from 'axios'
import { Message } from 'element-ui'

const service = axios.create({
  baseURL: process.env.VUE_APP_BASE_API,
  timeout: 15000
})

// 请求拦截器
service.interceptors.request.use(
  config => {
    const token = localStorage.getItem('token')
    if (token) {
      config.headers['Authorization'] = `Bearer ${token}`
    }
    return config
  },
  error => {
    return Promise.reject(error)
  }
)

// 响应拦截器
service.interceptors.response.use(
  response => {
    const res = response.data
    if (res.code !== 200) {
      Message.error(res.message || '请求失败')
      // token 过期处理
      if (res.code === 401) {
        // 跳转登录页
      }
      return Promise.reject(new Error(res.message || '请求失败'))
    }
    return res
  },
  error => {
    Message.error(error.message || '网络异常')
    return Promise.reject(error)
  }
)

export default service
```

### API 模块化

按业务模块组织 API 文件：

```js
// api/user.js
import request from '@/utils/request'

export function getUserInfo() {
  return request.get('/user/info')
}

export function updateUser(data) {
  return request.put('/user/info', data)
}
```

```js
// api/order.js
import request from '@/utils/request'

export function getOrderList(params) {
  return request.get('/order/list', { params })
}
```

## 响应数据结构统一

后端接口响应格式必须统一为：

```json
{
  "code": 200,
  "message": "操作成功",
  "data": {}
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| code | number | 状态码，200 表示成功 |
| message | string | 提示信息 |
| data | any | 业务数据 |

常见状态码约定：

| code | 含义 |
|------|------|
| 200 | 成功 |
| 400 | 参数错误 |
| 401 | 未授权 / token 过期 |
| 403 | 无权限 |
| 500 | 服务器错误 |

## 数据格式化

- 数据格式化在前端完成，不要依赖后端返回格式化后的数据
- 统一在工具函数或过滤器中处理

```js
// utils/format.js

/** 格式化金额（分 → 元） */
export function formatAmount(amount) {
  return (amount / 100).toFixed(2)
}

/** 格式化日期 */
export function formatDate(timestamp, fmt = 'YYYY-MM-DD HH:mm:ss') {
  // 使用 dayjs 或自定义实现
}

/** 格式化手机号（中间四位隐藏） */
export function formatPhone(phone) {
  return phone.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2')
}
```

## 分页参数标准化

所有分页接口统一使用以下参数：

```js
// 请求参数
{
  page: 1,        // 当前页码，从 1 开始
  pageSize: 20    // 每页条数
}

// 响应数据
{
  "code": 200,
  "data": {
    "list": [],          // 当前页数据
    "total": 100,        // 总条数
    "page": 1,           // 当前页码
    "pageSize": 20       // 每页条数
  }
}
```

分页组件封装示例：

```vue
<template>
  <el-pagination
    :current-page="currentPage"
    :page-size="pageSize"
    :total="total"
    layout="total, prev, pager, next, jumper"
    @current-change="handlePageChange"
  />
</template>

<script>
export default {
  props: {
    total: { type: Number, default: 0 },
    page: { type: Number, default: 1 },
    pageSize: { type: Number, default: 20 }
  },
  computed: {
    currentPage() {
      return this.page
    }
  },
  methods: {
    handlePageChange(page) {
      this.$emit('page-change', { page, pageSize: this.pageSize })
    }
  }
}
</script>
```

## 本地存储规范

封装 `localStorage` / `sessionStorage` 操作，统一处理序列化和过期时间：

```js
// utils/storage.js

/**
 * 设置本地存储
 * @param {string} key - 存储键名
 * @param {any} value - 存储值
 * @param {number} expire - 过期时间（秒），不传则永不过期
 */
export function setStorage(key, value, expire) {
  const data = {
    value,
    time: Date.now(),
    expire: expire ? expire * 1000 : null
  }
  localStorage.setItem(key, JSON.stringify(data))
}

/**
 * 获取本地存储
 * @param {string} key - 存储键名
 * @returns {any} 存储值，过期或不存在返回 null
 */
export function getStorage(key) {
  const item = localStorage.getItem(key)
  if (!item) return null

  const data = JSON.parse(item)
  if (data.expire && Date.now() - data.time > data.expire) {
    localStorage.removeItem(key)
    return null
  }
  return data.value
}

/**
 * 移除本地存储
 */
export function removeStorage(key) {
  localStorage.removeItem(key)
}
```

### 键名命名规范

- 使用前缀避免冲突：`APP_模块_名称`
- 示例：`APP_USER_TOKEN`、`APP_CART_LIST`

## 错误处理

- 网络错误：统一在响应拦截器中提示
- 业务错误：根据 `code` 在拦截器中处理通用错误，特殊错误在组件中处理
- 表单验证：前端完成基础校验后再提交
- 禁止在组件中直接使用 `axios`，必须通过 `@/api/` 模块调用
