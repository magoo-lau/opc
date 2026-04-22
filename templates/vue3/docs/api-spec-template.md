# API 接口规范文档

## 文档信息

| 项目 | 内容 |
|------|------|
| 项目名称 |  |
| 基础地址 |  |
| 作者 |  |
| 创建日期 |  |

## 1. 通用约定

### 1.1 请求基础地址

| 环境 | 地址 |
|------|------|
| 开发 | http://localhost:3000/api |
| 测试 | https://staging-api.example.com/api |
| 生产 | https://api.example.com/api |

### 1.2 请求头

| Header | 说明 | 示例 |
|--------|------|------|
| Content-Type | 请求体格式 | application/json |
| Authorization | 认证令牌 | Bearer xxx |

### 1.3 响应格式

```json
{
  "code": 200,
  "message": "操作成功",
  "data": {}
}
```

### 1.4 状态码

| code | 含义 | 前端处理 |
|------|------|----------|
| 200 | 成功 | 正常处理 |
| 400 | 参数错误 | 提示错误信息 |
| 401 | 未授权 | 跳转登录页 |
| 403 | 无权限 | 提示无权限 |
| 404 | 资源不存在 | 提示不存在 |
| 500 | 服务器错误 | 提示系统异常 |

## 2. 接口列表

### 2.1 用户模块

#### POST /api/user/login

用户登录

**请求参数：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| username | string | 是 | 用户名 |
| password | string | 是 | 密码 |

**响应数据：**

```json
{
  "code": 200,
  "data": {
    "token": "xxx",
    "userInfo": {
      "id": 1,
      "username": "admin",
      "nickname": "管理员"
    }
  }
}
```

**前端类型定义：**

```ts
interface LoginParams {
  username: string
  password: string
}

interface LoginResult {
  token: string
  userInfo: UserInfo
}
```

#### GET /api/user/info

获取当前用户信息

**请求参数：** 无（通过 token 识别）

**响应数据：**

```json
{
  "code": 200,
  "data": {
    "id": 1,
    "username": "admin",
    "nickname": "管理员",
    "permissions": ["user:view", "user:create"]
  }
}
```

### 2.2 [模块名称]

#### [METHOD] /api/[path]

[接口描述]

**请求参数：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
|  |  |  |  |

**响应数据：**

```json
{
  "code": 200,
  "data": {}
}
```

**前端类型定义：**

```ts
// types/[module].ts
interface XxxParams {
  // ...
}

interface XxxResult {
  // ...
}
```

## 3. 分页接口约定

所有列表接口统一使用以下格式：

**请求参数：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | number | 是 | 页码，从 1 开始 |
| pageSize | number | 是 | 每页条数 |

**响应数据：**

```json
{
  "code": 200,
  "data": {
    "list": [],
    "total": 100,
    "page": 1,
    "pageSize": 20
  }
}
```

**前端类型定义：**

```ts
// types/api.ts
interface PageParams {
  page: number
  pageSize: number
}

interface PageResult<T> {
  list: T[]
  total: number
  page: number
  pageSize: number
}
```

## 4. 枚举值定义

| 枚举名 | 值 | 说明 |
|--------|----|------|
| status | 0 | 禁用 |
| status | 1 | 启用 |

## 5. 变更记录

| 日期 | 版本 | 变更内容 |
|------|------|----------|
|  | v1.0 | 初版 |
