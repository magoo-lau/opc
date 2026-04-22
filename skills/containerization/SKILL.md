---
name: containerization
description: 容器化，编写 Dockerfile 和 docker-compose 配置
---

# 容器化配置

编写 Dockerfile 和 docker-compose 配置，实现应用的容器化构建和运行。

## Dockerfile 最佳实践

### 多阶段构建

```dockerfile
# 构建阶段
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# 运行阶段
FROM node:20-alpine AS runner
WORKDIR /app
RUN addgroup -g 1001 appgroup && adduser -u 1001 -G appgroup -s /bin/sh -D appuser
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER appuser
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

### 关键要点

- **最小基础镜像**：优先使用 Alpine 变体（如 `node:20-alpine`）
- **不使用 root**：创建专用用户运行应用
- **层缓存优化**：先复制依赖文件（package.json）并安装，再复制源码，减少重复构建
- **最小拷贝**：只拷贝运行所需的文件，不包含构建工具和源码

## .dockerignore

配置 `.dockerignore` 排除不需要的文件：

```
node_modules
.git
.env
*.md
test
coverage
```

## docker-compose 配置

为不同环境提供配置：

- **开发环境（docker-compose.yml）**：挂载本地代码、热重载、暴露调试端口
- **测试环境**：与开发类似，用于运行集成测试和 E2E 测试
- **生产环境（docker-compose.prod.yml）**：不挂载本地代码，使用构建好的镜像，配置资源限制

### 服务编排

- 应用服务
- 数据库（PostgreSQL / MySQL / MongoDB 等）
- 缓存（Redis 等）
- 反向代理（Nginx 等，按需）

## 镜像优化

- 合并 RUN 指令减少镜像层数
- 清理包管理器缓存
- 使用多阶段构建分离构建依赖和运行依赖
- 固定基础镜像版本标签，不使用 `latest`
