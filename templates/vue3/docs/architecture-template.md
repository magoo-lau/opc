# 前端架构设计文档

## 文档信息

| 项目 | 内容 |
|------|------|
| 项目名称 |  |
| 技术栈 | Vue 3 + TypeScript + Pinia + Vue Router 4 + Vite |
| 作者 |  |
| 创建日期 |  |

## 1. 架构概述

### 1.1 技术选型

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.x | 前端框架（Composition API） |
| TypeScript | 5.x | 类型系统 |
| Vue Router | 4.x | 路由管理 |
| Pinia | 2.x | 状态管理 |
| TanStack Query | 5.x | 服务端状态管理 |
| Axios | 1.x | HTTP 请求 |
| Vite | 5.x | 构建工具 |
| Element Plus / 其他 |  | UI 组件库 |
| SCSS |  | CSS 预处理器 |

### 1.2 架构图

```
┌─────────────────────────────────────────────┐
│                   浏览器                      │
├─────────────────────────────────────────────┤
│  Vue Router 4 ──→ 路由守卫 ──→ 权限校验       │
│       │                                      │
│  Views ──→ Components                       │
│       │         │                            │
│  Composables   Pinia Stores                 │
│       │              │                       │
│  TanStack Query ──→ 缓存层                   │
│       │                                      │
│  API Layer ──→ Axios ──→ 后端 API            │
└─────────────────────────────────────────────┘
```

## 2. 目录结构

```
src/
├── api/              # API 请求
├── assets/           # 静态资源
├── components/       # 通用组件
├── composables/      # 组合式函数
├── views/            # 页面组件
├── router/           # 路由
├── stores/           # Pinia stores
├── types/            # TypeScript 类型定义
├── utils/            # 工具函数
├── styles/           # 全局样式
├── layouts/          # 布局组件
├── App.vue
└── main.ts
```

## 3. 核心模块设计

### 3.1 路由设计

- 使用 Vue Router 4，命名路由
- 路由懒加载
- 路由守卫处理鉴权和权限
- 按业务模块拆分路由配置
- 支持动态路由（权限菜单）

### 3.2 状态管理设计

- 使用 Pinia（Setup Store 风格）
- 全局状态：用户信息、权限、应用配置（Pinia Store）
- 服务端状态：列表数据、详情数据（TanStack Query）
- 组件私有状态：ref / reactive（组件内）
- 三层状态管理分工明确，不混用

### 3.3 网络层设计

- Axios 实例统一封装（TypeScript 类型）
- 请求拦截器：附加 token
- 响应拦截器：统一错误处理
- API 按模块组织，返回值标注类型
- TanStack Query 管理请求缓存和状态

### 3.4 权限设计

- 路由级权限：meta + 全局守卫
- 按钮级权限：自定义指令 v-permission
- 菜单权限：后端返回菜单数据，动态添加路由

### 3.5 类型系统设计

- 所有 API 请求和响应定义 TypeScript 类型
- Props 和 Emits 使用类型声明
- composable 返回值自动推导类型
- 严格模式，禁止 any

## 4. 构建与部署

| 环境 | 构建命令 | 部署方式 |
|------|----------|----------|
| 开发 | npm run dev | Vite devServer |
| 测试 | npm run build:staging | 部署到测试服务器 |
| 生产 | npm run build | Nginx 部署 |

## 5. 性能优化策略

- 路由懒加载
- 组件按需引入（Element Plus）
- TanStack Query 请求缓存和去重
- Vite 代码分割和 Tree Shaking
- 图片压缩和懒加载
- Gzip 压缩（Nginx 开启）
- 静态资源 CDN
- 虚拟列表（大列表场景）

## 6. 安全策略

- XSS 防护：对用户输入进行转义
- CSRF 防护：token 验证
- 敏感数据不存储在 localStorage
- 生产环境移除 console.log
- TypeScript 类型检查防止类型漏洞
