# React 项目结构

## 技术选型

- 构建工具：Vite
- 语言：TypeScript（strict mode）
- 路由：React Router v6
- 状态管理：Zustand / Redux Toolkit
- 服务端状态：React Query (TanStack Query)

## 目录结构

```
src/
├── api/              # API 请求层
│   ├── client.ts     # axios/fetch 实例配置
│   └── interceptors.ts # 请求/响应拦截器
├── assets/           # 静态资源
│   ├── images/       # 图片
│   └── fonts/        # 字体
├── components/       # UI 基础组件
│   └── ui/           # 通用 UI 组件（Button/Input/Modal 等）
├── features/         # 按功能模块组织
│   └── {feature}/
│       ├── components/  # 功能专属组件
│       ├── hooks/       # 功能专属 Hook
│       ├── api.ts       # 功能专属 API 调用
│       └── types.ts     # 功能专属类型
├── hooks/            # 全局自定义 Hook
├── layouts/          # 布局组件
│   ├── MainLayout.tsx
│   └── AuthLayout.tsx
├── pages/            # 页面组件
│   ├── Home.tsx
│   └── NotFound.tsx
├── router/           # 路由配置
│   └── index.tsx
├── stores/           # 全局状态（Zustand/Redux）
│   └── useAppStore.ts
├── types/            # 全局 TypeScript 类型
│   ├── api.ts        # API 响应通用类型
│   └── common.ts     # 公共类型
├── utils/            # 工具函数
│   ├── format.ts     # 格式化
│   └── validate.ts   # 校验
├── styles/           # 全局样式
│   ├── globals.css   # 全局基础样式
│   └── variables.css # CSS 变量
├── App.tsx           # 根组件
└── main.tsx          # 入口文件
```

## 各目录职责说明

### api/

API 请求封装层，负责：
- HTTP 客户端实例创建
- 请求/响应拦截器
- 统一错误处理
- 基础 URL 和超时配置

### components/

无业务逻辑的通用 UI 组件：
- 不依赖具体业务数据
- 通过 Props 完全控制
- 可跨项目复用

### features/

按功能模块组织业务代码。每个 feature 是自包含的：
- `components/`：该功能独有的组件
- `hooks/`：该功能独有的 Hook
- `api.ts`：该功能的 API 调用函数
- `types.ts`：该功能的类型定义

### hooks/

跨功能共享的自定义 Hook：
- `useDebounce.ts`
- `useLocalStorage.ts`
- `useMediaQuery.ts`

### layouts/

页面布局组件，定义页面的整体骨架结构。

### pages/

路由对应的顶层页面组件。页面组件负责：
- 数据获取（React Query）
- 组合功能组件
- 页面级状态

### router/

路由配置集中管理，支持嵌套路由和懒加载。

### stores/

全局共享状态，仅存放跨功能的 UI 状态（主题、语言等）。

### types/

全局共享的 TypeScript 类型定义。

### utils/

纯工具函数，无副作用，无框架依赖。

### styles/

全局样式文件和 CSS 变量定义。

## 配置文件

项目根目录下的关键配置文件：

```
.
├── vite.config.ts          # Vite 配置
├── tsconfig.json            # TypeScript 配置
├── .eslintrc.cjs            # ESLint 配置
├── .prettierrc              # Prettier 配置
├── tailwind.config.ts       # Tailwind 配置（如使用）
├── .env                     # 环境变量
├── .env.local               # 本地环境变量（不提交）
├── .gitignore
└── package.json
```

## Vite 路径别名配置

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```
