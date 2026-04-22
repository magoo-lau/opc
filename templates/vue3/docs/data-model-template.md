# 前端数据模型文档

## 文档信息

| 项目 | 内容 |
|------|------|
| 项目名称 |  |
| 作者 |  |
| 创建日期 |  |

## 1. 概述

本文档定义前端使用的数据模型，包括接口数据结构、TypeScript 类型定义和本地数据结构。

## 2. 数据模型定义

### 2.1 用户（User）

**TypeScript 类型：**

```ts
// types/user.ts

/** 用户信息 */
export interface UserInfo {
  id: number
  username: string
  nickname: string
  avatar: string
  phone: string
  email: string
  status: UserStatus
  createdAt: string
  updatedAt: string
}

/** 用户状态枚举 */
export enum UserStatus {
  DISABLED = 0,
  ENABLED = 1
}

/** 登录参数 */
export interface LoginParams {
  username: string
  password: string
}

/** 登录结果 */
export interface LoginResult {
  token: string
  userInfo: UserInfo
}
```

**字段说明：**

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
| id | number | 用户 ID | 1 |
| username | string | 用户名 | admin |
| nickname | string | 昵称 | 管理员 |
| avatar | string | 头像 URL | https://... |
| phone | string | 手机号 | 138****1234 |
| email | string | 邮箱 | admin@example.com |
| status | UserStatus | 状态（0 禁用 / 1 启用） | 1 |
| createdAt | string | 创建时间 | 2024-01-01 00:00:00 |
| updatedAt | string | 更新时间 | 2024-01-01 00:00:00 |

### 2.2 [实体名称]

```ts
// types/[module].ts
export interface XxxEntity {
  // ...
}
```

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
|  |  |  |  |

## 3. 枚举定义

### 3.1 状态枚举

```ts
// types/enums.ts

/** 通用状态 */
export enum Status {
  DISABLED = 0,
  ENABLED = 1
}

/** 状态文本映射 */
export const STATUS_MAP: Record<Status, string> = {
  [Status.DISABLED]: '禁用',
  [Status.ENABLED]: '启用'
}
```

### 3.2 [枚举名称]

```ts
export enum XxxEnum {
  // ...
}

export const XXX_MAP: Record<XxxEnum, string> = {
  // ...
}
```

## 4. 前端数据转换

### 4.1 接口数据 → 页面展示

| 源字段 | 转换方式 | 目标展示 |
|--------|----------|----------|
| status | STATUS_MAP[value] | 启用/禁用 |
| createdAt | formatDate(value) | 2024-01-01 00:00:00 |
| amount | formatAmount(value) | 100.00 |

### 4.2 表单数据 → 接口请求

| 表单字段 | 转换方式 | 接口字段 |
|----------|----------|----------|
| dateRange | [start, end] → { startDate, endDate } | startDate, endDate |
| amount | value * 100 | amount（分） |

## 5. 本地存储数据结构

| 键名 | 存储类型 | TypeScript 类型 | 说明 |
|------|----------|-----------------|------|
| APP_USER_TOKEN | localStorage | string | 用户 token |
| APP_USER_INFO | localStorage | UserInfo | 用户信息 |
| APP_PERMISSIONS | localStorage | string[] | 权限列表 |

## 6. Pinia Store 数据结构

### 6.1 user store

```ts
{
  token: Ref<string>                    // 认证 token
  userInfo: Ref<UserInfo | null>        // 用户信息
  isLoggedIn: ComputedRef<boolean>      // 是否已登录
  permissions: ComputedRef<string[]>    // 权限列表
}
```

### 6.2 app store

```ts
{
  sidebarCollapsed: Ref<boolean>        // 侧边栏是否收起
  loading: Ref<boolean>                 // 全局加载状态
}
```
