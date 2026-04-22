# Vue3 项目结构

使用 Vite + TypeScript 创建项目，推荐目录结构如下：

```
project-root/
├── public/
│   └── favicon.ico
├── src/
│   ├── api/                    # API 请求模块
│   │   ├── user.ts             # 用户相关接口
│   │   ├── order.ts            # 订单相关接口
│   │   └── index.ts            # API 统一导出
│   ├── assets/                 # 静态资源（会被 Vite 处理）
│   │   ├── images/             # 图片
│   │   ├── fonts/              # 字体
│   │   └── icons/              # 图标
│   ├── components/             # 通用组件
│   │   ├── common/             # 基础组件
│   │   │   ├── AppButton.vue
│   │   │   ├── AppDialog.vue
│   │   │   └── AppTable.vue
│   │   └── business/           # 业务通用组件
│   │       ├── UserSelect.vue
│   │       └── DateRange.vue
│   ├── composables/            # 组合式函数
│   │   ├── useAuth.ts          # 认证相关
│   │   ├── usePagination.ts    # 分页逻辑
│   │   └── useLoading.ts       # 加载状态
│   ├── views/                  # 页面组件（按路由对应）
│   │   ├── login/
│   │   │   └── index.vue
│   │   ├── home/
│   │   │   └── index.vue
│   │   ├── user/
│   │   │   ├── list.vue
│   │   │   ├── detail.vue
│   │   │   ├── composables/    # 页面专属 composable
│   │   │   │   └── useUserList.ts
│   │   │   └── components/     # 页面私有组件
│   │   │       └── UserCard.vue
│   │   └── error/
│   │       ├── 404.vue
│   │       └── 403.vue
│   ├── router/                 # 路由
│   │   ├── index.ts            # 路由实例和守卫
│   │   └── modules/            # 路由模块
│   │       ├── user.ts
│   │       └── order.ts
│   ├── stores/                 # Pinia stores
│   │   ├── user.ts             # 用户状态
│   │   ├── app.ts              # 应用状态
│   │   └── permission.ts       # 权限状态
│   ├── types/                  # TypeScript 类型定义
│   │   ├── api.ts              # 接口通用类型
│   │   ├── user.ts             # 用户相关类型
│   │   ├── order.ts            # 订单相关类型
│   │   └── env.d.ts            # 环境变量类型声明
│   ├── utils/                  # 工具函数
│   │   ├── request.ts          # axios 封装
│   │   ├── storage.ts          # 本地存储封装
│   │   ├── format.ts           # 格式化工具
│   │   └── validate.ts         # 校验工具
│   ├── styles/                 # 全局样式
│   │   ├── variables.scss      # SCSS 变量
│   │   ├── mixins.scss         # SCSS 混入
│   │   ├── reset.scss          # 样式重置
│   │   └── global.scss         # 全局样式入口
│   ├── layouts/                # 布局组件
│   │   ├── DefaultLayout.vue
│   │   └── AdminLayout.vue
│   ├── App.vue                 # 根组件
│   └── main.ts                 # 入口文件
├── tests/                      # 测试
│   └── unit/
├── .env                        # 环境变量（通用）
├── .env.development            # 开发环境变量
├── .env.production             # 生产环境变量
├── .eslintrc.cjs               # ESLint 配置
├── .prettierrc                 # Prettier 配置
├── tsconfig.json               # TypeScript 配置
├── vite.config.ts              # Vite 配置
├── index.html                  # HTML 入口
└── package.json
```

## 关键文件说明

### main.ts

```ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import { VueQueryPlugin } from '@tanstack/vue-query'
import App from './App.vue'
import router from './router'

import './styles/global.scss'

const app = createApp(App)

app.use(createPinia())
app.use(router)
app.use(VueQueryPlugin)

app.mount('#app')
```

### vite.config.ts

```ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { resolve } from 'path'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src')
    }
  },
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:3000',
        changeOrigin: true
      }
    }
  },
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@import "@/styles/variables.scss";`
      }
    }
  }
})
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "jsx": "preserve",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    },
    "types": ["vite/client"]
  },
  "include": ["src/**/*.ts", "src/**/*.vue"]
}
```

### 环境变量

```bash
# .env.development
VITE_BASE_API=/api
VITE_APP_TITLE=项目名称（开发）

# .env.production
VITE_BASE_API=https://api.example.com
VITE_APP_TITLE=项目名称
```

### env.d.ts

```ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_BASE_API: string
  readonly VITE_APP_TITLE: string
}

interface ImportMeta {
  readonly env: ImportMetaEnv
}
```
