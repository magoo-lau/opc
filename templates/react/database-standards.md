# 前端数据规范

## API 请求层

### 请求工具选择

使用 `fetch` 或 `axios`，项目内统一一种。

### 统一错误处理

配置请求/响应拦截器，统一处理错误：

```typescript
// api/client.ts
import axios from 'axios';

const client = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// 请求拦截器
client.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// 响应拦截器
client.interceptors.response.use(
  (response) => response.data,
  (error) => {
    if (error.response?.status === 401) {
      // 跳转登录
    }
    return Promise.reject(error);
  }
);

export default client;
```

## 响应数据结构

统一响应格式：

```typescript
interface ApiResponse<T = unknown> {
  code: number;       // 业务状态码，0 表示成功
  message: string;    // 提示信息
  data: T;            // 业务数据
}

interface PaginatedData<T> {
  list: T[];
  total: number;
  page: number;
  pageSize: number;
}

type PaginatedResponse<T> = ApiResponse<PaginatedData<T>>;
```

## 分页参数标准化

```typescript
interface PaginationParams {
  page: number;       // 当前页码，从 1 开始
  pageSize: number;   // 每页条数
}

interface QueryParams extends PaginationParams {
  keyword?: string;
  sortBy?: string;
  sortOrder?: 'asc' | 'desc';
}
```

分页组件应使用统一的参数格式，查询参数与分页参数合并后发送请求。

## 数据格式化

- 数据格式化在前端完成，不在后端返回格式化后的字符串
- 使用工具函数集中处理格式化逻辑

```typescript
// utils/format.ts
export function formatDate(date: string): string {
  return new Date(date).toLocaleDateString('zh-CN');
}

export function formatCurrency(amount: number): string {
  return `¥${amount.toFixed(2)}`;
}

export function formatFileSize(bytes: number): string {
  if (bytes < 1024) return `${bytes}B`;
  if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)}KB`;
  return `${(bytes / (1024 * 1024)).toFixed(1)}MB`;
}
```

## React Query 管理

### 查询缓存

```typescript
// 按 feature 组织 queryKey
const queryKey = {
  users: ['users'] as const,
  user: (id: number) => ['users', id] as const,
  userPosts: (id: number) => ['users', id, 'posts'] as const,
};

// 配置缓存时间
const { data } = useQuery({
  queryKey: queryKey.users,
  queryFn: fetchUsers,
  staleTime: 5 * 60 * 1000,      // 5 分钟内不重新请求
  gcTime: 30 * 60 * 1000,         // 30 分钟后清除缓存
});
```

### 缓存失效

```typescript
const mutation = useMutation({
  mutationFn: updateUser,
  onSuccess: (_data, variables) => {
    // 精确失效相关查询
    queryClient.invalidateQueries({ queryKey: queryKey.user(variables.id) });
    // 或失效整个 users 前缀
    queryClient.invalidateQueries({ queryKey: ['users'] });
  },
});
```

### 乐观更新

```typescript
const mutation = useMutation({
  mutationFn: updateTodo,
  onMutate: async (newTodo) => {
    await queryClient.cancelQueries({ queryKey: ['todos'] });
    const previous = queryClient.getQueryData(['todos']);
    queryClient.setQueryData(['todos'], (old: Todo[]) =>
      old.map((t) => (t.id === newTodo.id ? newTodo : t))
    );
    return { previous };
  },
  onError: (_err, _newTodo, context) => {
    queryClient.setQueryData(['todos'], context?.previous);
  },
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ['todos'] });
  },
});
```

## 表单数据管理

### React Hook Form（推荐）

```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const schema = z.object({
  username: z.string().min(2, '用户名至少 2 个字符'),
  email: z.string().email('邮箱格式不正确'),
  password: z.string().min(8, '密码至少 8 位'),
});

type FormData = z.infer<typeof schema>;

function RegisterForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<FormData>({
    resolver: zodResolver(schema),
  });

  const onSubmit = (data: FormData) => {
    // 提交逻辑
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('username')} />
      {errors.username && <span>{errors.username.message}</span>}
      {/* ... */}
    </form>
  );
}
```

## 数据安全

### 禁止存储的敏感数据

以下数据不得存储在 `localStorage` 或 `sessionStorage`：

- 密码或密码哈希
- 完整的 JWT Token（如需持久登录应使用 HttpOnly Cookie）
- 个人身份信息（身份证号、银行卡号等）
- API 密钥

### 安全实践

```typescript
// token 存储使用 sessionStorage（关闭浏览器即失效）
// 或依赖 HttpOnly Cookie 由后端管理
const TOKEN_KEY = 'auth_token';

export const tokenStorage = {
  get: () => sessionStorage.getItem(TOKEN_KEY),
  set: (token: string) => sessionStorage.setItem(TOKEN_KEY, token),
  remove: () => sessionStorage.removeItem(TOKEN_KEY),
};
```

### 环境变量

敏感配置通过环境变量注入，不以硬编码形式出现在源码中：

```env
# .env.local（不提交到版本控制）
VITE_API_BASE_URL=https://api.example.com
VITE_APP_TITLE=我的应用
```

```typescript
// 使用
const apiUrl = import.meta.env.VITE_API_BASE_URL;
```
