# API 规范：{项目名称}

## 文档信息

| 字段 | 值 |
|------|------|
| 版本 | v1.0 |
| 作者 | {作者} |
| 日期 | {日期} |
| Base URL | `http://localhost:8080/api/v1` |

## 1. 通用约定

### 1.1 请求格式

- Content-Type: `application/json`
- 认证方式：`Authorization: Bearer {token}`

### 1.2 响应格式

**成功响应**：

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

**错误响应**：

```json
{
  "code": 40001,
  "message": "参数校验失败",
  "details": [
    { "field": "email", "message": "邮箱格式不正确" }
  ]
}
```

### 1.3 分页响应

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [],
    "total": 100,
    "page": 1,
    "pageSize": 20
  }
}
```

### 1.4 HTTP 状态码

| 状态码 | 含义 |
|--------|------|
| 200 | 成功 |
| 201 | 创建成功 |
| 204 | 删除成功（无返回体） |
| 400 | 请求参数错误 |
| 401 | 未认证 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 409 | 资源冲突 |
| 500 | 服务器内部错误 |

## 2. API 列表

### 2.1 用户模块

#### POST /api/v1/users

创建用户

**请求体**：

```json
{
  "email": "user@example.com",
  "name": "张三"
}
```

**响应**：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "name": "张三",
    "createdAt": "2024-01-01T00:00:00Z",
    "updatedAt": "2024-01-01T00:00:00Z"
  }
}
```

#### GET /api/v1/users/:id

获取用户详情

**路径参数**：

| 参数 | 类型 | 说明 |
|------|------|------|
| id | string (UUID) | 用户 ID |

**响应**：同创建用户响应

#### GET /api/v1/users

获取用户列表

**查询参数**：

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| page | int | 否 | 1 | 页码 |
| pageSize | int | 否 | 20 | 每页数量（最大 100） |
| keyword | string | 否 | - | 搜索关键词 |

**响应**：分页格式

#### PUT /api/v1/users/:id

更新用户

**请求体**：

```json
{
  "name": "李四",
  "email": "lisi@example.com"
}
```

**响应**：同创建用户响应

#### DELETE /api/v1/users/:id

删除用户

**响应**：HTTP 204

### 2.2 {其他模块}

{按照上述格式继续定义}
