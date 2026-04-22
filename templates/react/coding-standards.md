# React 编码规范

## 技术栈

- React 18+ 函数组件 + Hooks（不使用 class 组件）
- TypeScript（strict mode）
- Vite 构建工具

## 命名规范

| 类型 | 规则 | 示例 |
|------|------|------|
| 组件 | PascalCase | `UserProfile.tsx` |
| 自定义 Hook | use 前缀 | `useAuth.ts` |
| 工具函数 | camelCase | `formatDate.ts` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| 类型/接口 | PascalCase | `UserProfileProps` |
| CSS Module | camelCase | `styles.container` |

## 文件命名

- 组件文件：`PascalCase.tsx`（如 `Button.tsx`、`UserList.tsx`）
- 工具函数：`camelCase.ts`（如 `formatDate.ts`）
- Hook 文件：`useXxx.ts`（如 `useAuth.ts`）
- 类型文件：`types.ts` 或 `xxx.types.ts`
- 样式文件：`module.css` 或与组件同名

## 组件规范

### Props 定义

使用 `interface` 定义 Props，不使用 `type`：

```tsx
interface ButtonProps {
  variant: 'primary' | 'secondary';
  size?: 'sm' | 'md' | 'lg';
  onClick: () => void;
  children: React.ReactNode;
}

export function Button({ variant, size = 'md', onClick, children }: ButtonProps) {
  // ...
}
```

### 组件导出

使用命名导出，不用默认导出：

```tsx
// 推荐
export function UserProfile({ userId }: UserProfileProps) {
  // ...
}

// 不推荐
export default function UserProfile() { ... }
```

### 组件结构

```tsx
// 1. 导入
import { useState, useEffect } from 'react';
import { useNavigate } from 'react-router-dom';

// 2. 类型定义
interface XxxProps {
  // ...
}

// 3. 组件定义
export function Xxx({ }: XxxProps) {
  // 3a. Hooks
  const [state, setState] = useState();
  const navigate = useNavigate();

  // 3b. 事件处理函数
  const handleClick = () => { };

  // 3c. 副作用
  useEffect(() => { }, []);

  // 3d. 渲染
  return <div />;
}
```

## 状态管理

### 选择策略

| 场景 | 方案 |
|------|------|
| 组件内简单状态 | `useState` |
| 组件内复杂状态逻辑 | `useReducer` |
| 全局 UI 状态（主题、侧边栏等） | Zustand |
| 复杂全局状态 | Redux Toolkit |
| 服务端数据 | React Query (TanStack Query) |

### useState

```tsx
const [count, setCount] = useState(0);
const [user, setUser] = useState<User | null>(null);
```

### useReducer

适用于多个关联状态或复杂更新逻辑：

```tsx
type Action =
  | { type: 'SET_VALUE'; payload: string }
  | { type: 'RESET' };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'SET_VALUE':
      return { ...state, value: action.payload };
    case 'RESET':
      return initialState;
    default:
      return state;
  }
}
```

### Zustand

```tsx
import { create } from 'zustand';

interface AppStore {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

export const useAppStore = create<AppStore>((set) => ({
  theme: 'light',
  toggleTheme: () => set((state) => ({ theme: state.theme === 'light' ? 'dark' : 'light' })),
}));
```

## 副作用（useEffect）

- 依赖数组必须正确，不省略、不多余
- 清理函数处理订阅、定时器等资源释放
- 优先使用专用 Hook 替代原始 useEffect：

```tsx
// 不推荐
useEffect(() => {
  const handler = () => { };
  window.addEventListener('resize', handler);
  return () => window.removeEventListener('resize', handler);
}, []);

// 推荐使用 React Query 管理数据获取
const { data } = useQuery({
  queryKey: ['users', userId],
  queryFn: () => fetchUser(userId),
});
```

## React Query (TanStack Query)

### 查询

```tsx
const { data, isLoading, error } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
});
```

### 变更

```tsx
const mutation = useMutation({
  mutationFn: createTodo,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['todos'] });
  },
});
```

## 样式方案

### CSS Modules

```tsx
import styles from './Button.module.css';

export function Button() {
  return <button className={styles.primary}>点击</button>;
}
```

### Tailwind CSS

```tsx
export function Button() {
  return <button className="bg-blue-500 text-white px-4 py-2 rounded">点击</button>;
}
```

选择一种方案，不在同一项目中混用。

## TypeScript

- 开启 `strict: true`
- 避免使用 `any`，必要时用 `unknown` 并做类型守卫
- 使用泛型提高类型复用性
- API 响应定义明确的类型

```tsx
// API 响应类型
interface ApiResponse<T> {
  code: number;
  message: string;
  data: T;
}

interface User {
  id: number;
  name: string;
  email: string;
}

type UserResponse = ApiResponse<User>;
```

## 代码质量

### ESLint 配置

使用 `eslint-config-react-app` 或自定义规则集，核心规则：

- 禁止未使用的变量和导入
- React Hooks 规则检查
- TypeScript 严格类型检查

### Prettier 配置

```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2
}
```

### 提交前检查

使用 `lint-staged` + `husky` 在提交前自动格式化和 lint：

```json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{css,md,json}": ["prettier --write"]
  }
}
```
