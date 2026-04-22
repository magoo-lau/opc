# 前端设计规范

## 组件设计原则

### 单一职责

每个组件只做一件事。如果一个组件做了太多事情，将其拆分。

判断标准：
- 组件代码超过 200 行 → 考虑拆分
- 一个组件内有多个不相关的状态 → 考虑拆分
- 组件内有大段条件渲染 → 考虑拆分子组件

### 组合优于继承

使用组合模式构建组件，不使用继承：

```tsx
// 推荐：组合模式
function Card({ children, header, footer }: CardProps) {
  return (
    <div className={styles.card}>
      {header && <div className={styles.header}>{header}</div>}
      <div className={styles.body}>{children}</div>
      {footer && <div className={styles.footer}>{footer}</div>}
    </div>
  );
}

// 使用
<Card
  header={<h2>标题</h2>}
  footer={<Button>确认</Button>}
>
  内容
</Card>
```

## 组件分类

### 页面组件（pages/）

- 对应路由的顶层组件
- 负责组合功能组件和数据获取
- 不包含复杂 UI 逻辑

```tsx
// pages/UserProfile.tsx
export function UserProfile() {
  const { userId } = useParams();
  const { data: user, isLoading } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId!),
  });

  if (isLoading) return <Loading />;
  if (!user) return <NotFound />;

  return (
    <PageLayout>
      <UserHeader user={user} />
      <UserDetails user={user} />
      <UserPosts userId={user.id} />
    </PageLayout>
  );
}
```

### 功能组件（features/）

- 按业务功能组织的组件
- 包含该功能的所有相关组件、Hook、API 调用
- 尽量自包含，减少跨功能依赖

### UI 基础组件（components/ui/）

- 无业务逻辑的通用组件
- 通过 Props 控制行为和样式
- 可跨项目复用

```tsx
// components/ui/Button.tsx
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;
}

export function Button({
  variant = 'primary',
  size = 'md',
  loading = false,
  children,
  disabled,
  ...props
}: ButtonProps) {
  return (
    <button
      className={cn(styles.button, styles[variant], styles[size])}
      disabled={disabled || loading}
      {...props}
    >
      {loading ? <Spinner /> : children}
    </button>
  );
}
```

## 自定义 Hook 设计

### 设计原则

- 职责单一：每个 Hook 只做一件事
- 返回值稳定引用：使用 `useMemo` / `useCallback` 避免不必要的重渲染
- 命名清晰：以 `use` 开头，名称反映功能

### 常用 Hook 示例

```tsx
// hooks/useDebounce.ts
export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// hooks/useLocalStorage.ts
export function useLocalStorage<T>(key: string, initialValue: T) {
  const [storedValue, setStoredValue] = useState<T>(() => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch {
      return initialValue;
    }
  });

  const setValue = useCallback((value: T | ((val: T) => T)) => {
    const valueToStore = value instanceof Function ? value(storedValue) : value;
    setStoredValue(valueToStore);
    localStorage.setItem(key, JSON.stringify(valueToStore));
  }, [key, storedValue]);

  return [storedValue, setValue] as const;
}
```

## 状态管理分层

```
┌─────────────────────────────────┐
│    服务端状态（React Query）      │  ← API 数据、缓存、同步
├─────────────────────────────────┤
│    全局 UI 状态（Zustand/Redux）  │  ← 主题、侧边栏、全局通知
├─────────────────────────────────┤
│    组件内状态（useState/useReducer）│  ← 表单输入、UI 开关
└─────────────────────────────────┘
```

### 决策流程

1. 数据来自 API？ → React Query
2. 需要跨组件共享？ → Zustand / Redux
3. 仅当前组件使用？ → useState / useReducer

## 路由设计（React Router v6）

### 路由配置

```tsx
// router/index.tsx
import { createBrowserRouter } from 'react-router-dom';
import { lazy, Suspense } from 'react';

const Home = lazy(() => import('@/pages/Home'));
const Dashboard = lazy(() => import('@/pages/Dashboard'));
const UserList = lazy(() => import('@/pages/UserList'));

export const router = createBrowserRouter([
  {
    path: '/',
    element: <Layout />,
    errorElement: <ErrorBoundary />,
    children: [
      { index: true, element: <Home /> },
      {
        path: 'dashboard',
        element: <Dashboard />,
        children: [
          { path: 'users', element: <UserList /> },
        ],
      },
    ],
  },
]);
```

### 懒加载

对非首屏必需的页面使用 `React.lazy` + `Suspense`：

```tsx
const AdminPanel = lazy(() => import('@/pages/AdminPanel'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <AdminPanel />
    </Suspense>
  );
}
```

## 错误边界处理

### 全局错误边界

```tsx
import { Component, type ReactNode } from 'react';

interface Props {
  children: ReactNode;
}

interface State {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    console.error('ErrorBoundary caught:', error, info);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h1>页面出错了</h1>
          <button onClick={() => this.setState({ hasError: false })}>重试</button>
        </div>
      );
    }
    return this.props.children;
  }
}
```

### Query 错误处理

```tsx
function UserList() {
  const { data, error, refetch } = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  });

  if (error) {
    return (
      <ErrorFallback
        message="加载用户列表失败"
        onRetry={() => refetch()}
      />
    );
  }

  return <ul>{/* ... */}</ul>;
}
```

### 路由级错误边界

React Router v6 的 `errorElement` 配合 `useRouteError` 处理路由级错误：

```tsx
import { useRouteError, isRouteErrorResponse } from 'react-router-dom';

export function RouteErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    return <div>{error.status === 404 ? '页面不存在' : '请求错误'}</div>;
  }

  return <div>未知错误</div>;
}
```
