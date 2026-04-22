# Vue2 项目结构

使用 Vue CLI 创建项目，推荐目录结构如下：

```
project-root/
├── public/
│   ├── index.html              # HTML 模板
│   └── favicon.ico
├── src/
│   ├── api/                    # API 请求模块
│   │   ├── user.js             # 用户相关接口
│   │   ├── order.js            # 订单相关接口
│   │   └── index.js            # API 统一导出
│   ├── assets/                 # 静态资源（会被 webpack 处理）
│   │   ├── images/             # 图片
│   │   ├── fonts/              # 字体
│   │   └── icons/              # 图标
│   ├── components/             # 通用组件
│   │   ├── common/             # 基础组件（全局注册）
│   │   │   ├── AppButton.vue
│   │   │   ├── AppDialog.vue
│   │   │   └── AppTable.vue
│   │   └── business/           # 业务通用组件
│   │       ├── UserSelect.vue
│   │       └── DateRange.vue
│   ├── views/                  # 页面组件（按路由对应）
│   │   ├── login/
│   │   │   └── index.vue
│   │   ├── home/
│   │   │   └── index.vue
│   │   ├── user/
│   │   │   ├── list.vue
│   │   │   ├── detail.vue
│   │   │   └── components/     # 页面私有组件
│   │   │       └── UserCard.vue
│   │   └── error/
│   │       ├── 404.vue
│   │       └── 403.vue
│   ├── router/                 # 路由配置
│   │   ├── index.js            # 路由实例和全局守卫
│   │   └── modules/            # 路由模块（按业务拆分）
│   │       ├── user.js
│   │       └── order.js
│   ├── store/                  # Vuex 状态管理
│   │   ├── index.js            # Store 入口
│   │   ├── getters.js          # 全局 getters
│   │   └── modules/            # Store 模块
│   │       ├── user.js
│   │       ├── app.js
│   │       └── permission.js
│   ├── utils/                  # 工具函数
│   │   ├── request.js          # axios 封装
│   │   ├── storage.js          # 本地存储封装
│   │   ├── format.js           # 格式化工具
│   │   └── validate.js         # 校验工具
│   ├── directives/             # 自定义指令
│   │   ├── permission.js       # 权限指令
│   │   └── index.js            # 指令统一注册
│   ├── filters/                # 过滤器
│   │   └── index.js            # 过滤器统一注册
│   ├── styles/                 # 全局样式
│   │   ├── variables.scss      # SCSS 变量
│   │   ├── mixins.scss         # SCSS 混入
│   │   ├── reset.scss          # 样式重置
│   │   └── global.scss         # 全局样式入口
│   ├── mixins/                 # 混入（谨慎使用）
│   │   └── pagination.js
│   ├── App.vue                 # 根组件
│   └── main.js                 # 入口文件
├── tests/                      # 测试
│   └── unit/
├── .env                        # 环境变量（通用）
├── .env.development            # 开发环境变量
├── .env.production             # 生产环境变量
├── .eslintrc.js                # ESLint 配置
├── .prettierrc                 # Prettier 配置
├── vue.config.js               # Vue CLI 配置
├── babel.config.js             # Babel 配置
└── package.json
```

## 关键文件说明

### main.js

```js
import Vue from 'vue'
import App from './App.vue'
import router from './router'
import store from './store'

// 全局样式
import './styles/global.scss'

// 全局指令
import './directives'

// 全局过滤器
import './filters'

// 全局组件
import AppButton from '@/components/common/AppButton.vue'
Vue.component('AppButton', AppButton)

Vue.config.productionTip = false

new Vue({
  router,
  store,
  render: h => h(App)
}).$mount('#app')
```

### vue.config.js

```js
module.exports = {
  publicPath: process.env.NODE_ENV === 'production' ? '/app/' : '/',
  outputDir: 'dist',
  assetsDir: 'static',
  devServer: {
    port: 8080,
    proxy: {
      '/api': {
        target: 'http://localhost:3000',
        changeOrigin: true
      }
    }
  },
  css: {
    loaderOptions: {
      scss: {
        additionalData: `@import "@/styles/variables.scss";`
      }
    }
  }
}
```

### 环境变量

```bash
# .env.development
VUE_APP_BASE_API=/api
VUE_APP_TITLE=项目名称（开发）

# .env.production
VUE_APP_BASE_API=https://api.example.com
VUE_APP_TITLE=项目名称
```
