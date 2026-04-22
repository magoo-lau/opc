# API 接口规范文档

## 基本信息

| 项目 | 内容 |
|------|------|
| 项目名称 |  |
| 文档版本 |  |
| 基础路径 |  |
| 认证方式 | Bearer Token |

## 1. 通用约定

### 1.1 请求头

| Header | 值 | 说明 |
|--------|-----|------|
| Content-Type | application/json | 请求体格式 |
| Authorization | Bearer {token} | 认证令牌 |

### 1.2 响应格式

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

### 1.3 状态码

| 状态码 | 含义 |
|--------|------|
| 0 | 成功 |
| 400 | 请求参数错误 |
| 401 | 未认证 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 500 | 服务器错误 |

### 1.4 分页参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| page | number | 1 | 页码 |
| pageSize | number | 20 | 每页条数 |
| sortBy | string | - | 排序字段 |
| sortOrder | string | desc | 排序方向 |

### 1.5 分页响应

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [],
    "total": 100,
    "page": 1,
    "pageSize": 20
  }
}
```

## 2. 接口列表

### 2.1 [模块名称]

---

#### `GET /api/xxx` - 获取列表

**描述：**

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|

**响应示例：**

```json
{
  "code": 0,
  "message": "success",
  "data": []
}
```

---

#### `POST /api/xxx` - 创建

**描述：**

**请求体：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|

**响应示例：**

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

---

#### `GET /api/xxx/:id` - 获取详情

**描述：**

**路径参数：**

| 参数 | 类型 | 说明 |
|------|------|------|

**响应示例：**

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

---

#### `PUT /api/xxx/:id` - 更新

**描述：**

**请求体：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|

**响应示例：**

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

---

#### `DELETE /api/xxx/:id` - 删除

**描述：**

**响应示例：**

```json
{
  "code": 0,
  "message": "success",
  "data": null
}
```

---

## 3. 前端调用封装

```typescript
// api/xxx.ts
import client from './client';

export const getXxxList = (params: QueryParams) =>
  client.get('/api/xxx', { params });

export const getXxxById = (id: number) =>
  client.get(`/api/xxx/${id}`);

export const createXxx = (data: CreateXxxDto) =>
  client.post('/api/xxx', data);

export const updateXxx = (id: number, data: UpdateXxxDto) =>
  client.put(`/api/xxx/${id}`, data);

export const deleteXxx = (id: number) =>
  client.delete(`/api/xxx/${id}`);
```

## 4. Mock 数据

开发阶段使用 Mock Service Worker (MSW) 或 Vite 插件模拟接口：

```typescript
// mocks/handlers.ts
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/xxx', () => {
    return HttpResponse.json({
      code: 0,
      message: 'success',
      data: [],
    });
  }),
];
```
