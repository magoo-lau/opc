# 前端数据模型文档

## 基本信息

| 项目 | 内容 |
|------|------|
| 项目名称 |  |
| 文档版本 |  |
| 作者 |  |
| 创建日期 |  |

## 1. 通用类型

### 1.1 API 响应

```typescript
interface ApiResponse<T = unknown> {
  code: number;
  message: string;
  data: T;
}

interface PaginatedData<T> {
  list: T[];
  total: number;
  page: number;
  pageSize: number;
}

type PaginatedResponse<T> = ApiResponse<PaginatedData<T>>;
```

### 1.2 分页查询

```typescript
interface PaginationParams {
  page: number;
  pageSize: number;
}

interface QueryParams extends PaginationParams {
  keyword?: string;
  sortBy?: string;
  sortOrder?: 'asc' | 'desc';
}
```

## 2. 业务数据模型

### 2.1 [模型名称一]

```typescript
// types/xxx.ts

interface [ModelName] {
  id: number;
  // 字段列表
}

// 创建时的输入类型（不包含 id 和自动生成的字段）
interface Create[ModelName]Dto {
  // 字段列表
}

// 更新时的输入类型（所有字段可选）
interface Update[ModelName]Dto {
  // 字段列表（Partial）
}

// 列表查询参数
interface [ModelName]Query extends QueryParams {
  // 额外的查询条件
}
```

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|

### 2.2 [模型名称二]

（同上格式）

## 3. 枚举值定义

```typescript
// types/enums.ts

enum Status {
  Active = 'active',
  Inactive = 'inactive',
  Archived = 'archived',
}

const STATUS_LABELS: Record<Status, string> = {
  [Status.Active]: '启用',
  [Status.Inactive]: '停用',
  [Status.Archived]: '归档',
};
```

| 枚举 | 值 | 标签 |
|------|------|------|

## 4. 前端状态模型

### 4.1 全局状态（Zustand）

```typescript
// stores/useAppStore.ts

interface AppState {
  theme: 'light' | 'dark';
  sidebarOpen: boolean;
  locale: 'zh-CN' | 'en-US';
}

interface AppActions {
  toggleTheme: () => void;
  setSidebarOpen: (open: boolean) => void;
  setLocale: (locale: AppState['locale']) => void;
}

type AppStore = AppState & AppActions;
```

### 4.2 表单状态

```typescript
// 登录表单
interface LoginForm {
  username: string;
  password: string;
  remember: boolean;
}

// 注册表单
interface RegisterForm {
  username: string;
  email: string;
  password: string;
  confirmPassword: string;
}
```

## 5. 数据转换

### 5.1 API → 前端

```typescript
// 将后端数据转换为前端展示格式
function transformUser(apiUser: ApiUser): DisplayUser {
  return {
    ...apiUser,
    displayName: apiUser.nickname || apiUser.username,
    createdAt: new Date(apiUser.createdAt),
    statusLabel: STATUS_LABELS[apiUser.status],
  };
}
```

### 5.2 前端 → API

```typescript
// 将前端表单数据转换为 API 请求格式
function transformCreateParams(form: UserForm): CreateUserDto {
  return {
    username: form.username.trim(),
    email: form.email.toLowerCase(),
    roleIds: form.roles.map((r) => r.id),
  };
}
```

## 6. 数据校验（Zod）

```typescript
import { z } from 'zod';

const userSchema = z.object({
  username: z.string().min(2).max(20),
  email: z.string().email(),
  password: z.string().min(8),
  role: z.enum(['admin', 'user', 'viewer']),
});

type UserForm = z.infer<typeof userSchema>;
```
