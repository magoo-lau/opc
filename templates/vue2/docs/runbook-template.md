# 运维手册

## 文档信息

| 项目 | 内容 |
|------|------|
| 项目名称 |  |
| 技术栈 | Vue 2 + Nginx |
| 作者 |  |
| 创建日期 |  |

## 1. 项目概况

| 项目 | 内容 |
|------|------|
| 项目类型 | 前端 SPA |
| 仓库地址 |  |
| 线上地址 |  |
| 构建工具 | Vue CLI |
| 部署方式 | Nginx 静态文件托管 |

## 2. 本地开发

### 2.1 环境要求

- Node.js 16.x 或 18.x
- npm 8+

### 2.2 启动步骤

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run serve

# 默认地址
# http://localhost:8080
```

### 2.3 常用命令

| 命令 | 说明 |
|------|------|
| npm run serve | 启动开发服务器 |
| npm run build | 构建生产版本 |
| npm run lint | 代码检查 |
| npm run test:unit | 运行单元测试 |

## 3. 构建与部署

### 3.1 构建

```bash
# 生产构建
npm run build

# 构建产物在 dist/ 目录
```

### 3.2 部署

```bash
# Docker 部署
docker build -f docker/Dockerfile -t app-name .
docker run -d -p 80:80 app-name

# 或使用 docker-compose
docker-compose up -d
```

### 3.3 Nginx 配置要点

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    # SPA 路由 history 模式
    location / {
        try_files $uri $uri/ /index.html;
    }

    # 静态资源缓存
    location /static/ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Gzip 压缩
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
    gzip_min_length 1024;

    # API 代理（如需要）
    location /api/ {
        proxy_pass http://backend:3000;
    }
}
```

## 4. 环境变量

| 变量 | 说明 | 开发环境 | 生产环境 |
|------|------|----------|----------|
| VUE_APP_BASE_API | API 基础地址 | /api | https://api.example.com |
| VUE_APP_TITLE | 页面标题 |  |  |

## 5. 常见问题排查

### 5.1 页面白屏

**症状：** 访问页面显示空白。

**排查步骤：**
1. 打开浏览器控制台，查看是否有 JS 报错
2. 检查 Nginx 是否正常运行：`systemctl status nginx`
3. 检查静态文件是否存在：`ls /usr/share/nginx/html`
4. 检查 Nginx 配置中 `try_files` 是否正确

### 5.2 接口 404

**症状：** 页面加载正常，但接口请求返回 404。

**排查步骤：**
1. 检查 Nginx 代理配置是否正确
2. 检查后端服务是否正常运行
3. 检查请求路径是否匹配代理规则

### 5.3 路由刷新 404

**症状：** 页面内跳转正常，刷新后 404。

**解决方案：** 确认 Nginx 配置了 `try_files $uri $uri/ /index.html;`

### 5.4 构建失败

**排查步骤：**
1. 检查 Node.js 版本是否符合要求
2. 删除 node_modules 重新安装：`rm -rf node_modules && npm install`
3. 检查是否有语法错误：`npm run lint`

## 6. 监控与告警

| 监控项 | 工具 | 告警条件 |
|--------|------|----------|
| 页面可用性 |  | 连续 3 次检测失败 |
| 接口错误率 |  | 5 分钟内错误率 > 5% |
| 页面加载时间 |  | 首屏加载 > 5 秒 |

## 7. 联系人

| 角色 | 姓名 | 联系方式 |
|------|------|----------|
| 前端负责人 |  |  |
| 后端负责人 |  |  |
| 运维负责人 |  |  |
