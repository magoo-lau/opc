# 运维手册

## 基本信息

| 项目 | 内容 |
|------|------|
| 项目名称 |  |
| 文档版本 |  |
| 最后更新 |  |

## 1. 服务概述

### 1.1 系统架构

```
用户 → CDN → Nginx → 静态文件（React SPA）
                   → 反向代理 → 后端 API
```

### 1.2 技术栈

- 前端：React + TypeScript + Vite
- 部署：Docker + Nginx
- CI/CD：GitHub Actions

## 2. 环境配置

### 2.1 环境变量

| 变量名 | 说明 | 示例值 |
|--------|------|--------|
| VITE_API_BASE_URL | API 基础地址 | https://api.example.com |
| VITE_APP_TITLE | 应用标题 | 我的系统 |
| VITE_APP_ENV | 环境标识 | production |

### 2.2 构建配置

```bash
# 安装依赖
npm ci

# 开发环境启动
npm run dev

# 生产构建
npm run build

# 本地预览构建产物
npm run preview
```

## 3. 部署操作

### 3.1 Docker 部署

```bash
# 构建镜像
docker build -f docker/Dockerfile -t app:latest .

# 运行容器
docker run -d -p 80:80 --name app app:latest

# 查看日志
docker logs -f app
```

### 3.2 Docker Compose 部署

```bash
# 启动服务
docker compose up -d

# 查看状态
docker compose ps

# 查看日志
docker compose logs -f app

# 重启服务
docker compose restart app

# 停止服务
docker compose down
```

### 3.3 更新部署

```bash
# 拉取最新代码
git pull origin main

# 重新构建并启动
docker compose up -d --build app
```

## 4. Nginx 配置

```nginx
server {
    listen 80;
    server_name example.com;
    root /usr/share/nginx/html;
    index index.html;

    # SPA 路由支持
    location / {
        try_files $uri $uri/ /index.html;
    }

    # 静态资源缓存
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # API 反向代理
    location /api/ {
        proxy_pass http://backend:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # gzip 压缩
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml;
    gzip_min_length 1024;
}
```

## 5. 常见问题排查

### 5.1 页面白屏

**现象：** 访问页面显示空白。

**排查步骤：**
1. 打开浏览器开发者工具，检查 Console 是否有报错
2. 检查 Network 请求，确认 JS/CSS 文件是否加载成功
3. 确认 `index.html` 中资源路径是否正确
4. 检查 Nginx 配置的 `root` 路径是否指向正确的构建产物目录

### 5.2 路由 404

**现象：** 刷新页面或直接访问子路由返回 404。

**排查步骤：**
1. 确认 Nginx 配置了 `try_files $uri $uri/ /index.html`
2. 检查 React Router 配置是否正确

### 5.3 API 请求失败

**现象：** 接口请求报错或无响应。

**排查步骤：**
1. 检查浏览器 Network 面板，确认请求 URL 是否正确
2. 确认环境变量 `VITE_API_BASE_URL` 配置正确
3. 检查 Nginx 反向代理配置是否生效
4. 确认后端服务是否正常运行

### 5.4 构建失败

**现象：** `npm run build` 报错。

**排查步骤：**
1. 检查 TypeScript 类型错误：`npx tsc --noEmit`
2. 检查 ESLint 错误：`npm run lint`
3. 清除缓存重新安装：`rm -rf node_modules && npm ci`
4. 检查 Node.js 版本是否匹配

## 6. 监控与告警

### 6.1 监控指标

| 指标 | 说明 | 告警阈值 |
|------|------|----------|
| 页面加载时间 | 首屏渲染时间 | > 3s |
| API 错误率 | 请求失败比例 | > 5% |
| JS 错误率 | 运行时错误 | > 0.1% |

### 6.2 日志查看

```bash
# Nginx 访问日志
docker exec app tail -f /var/log/nginx/access.log

# Nginx 错误日志
docker exec app tail -f /var/log/nginx/error.log
```

## 7. 应急联系方式

| 角色 | 姓名 | 联系方式 |
|------|------|----------|
| 前端负责人 |  |  |
| 后端负责人 |  |  |
| 运维负责人 |  |  |
