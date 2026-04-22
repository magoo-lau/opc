# 运维手册：{项目名}

> 版本：1.0
> 作者：
> 日期：

## 1. 服务概述

| 项目 | 值 |
|------|------|
| 服务名称 |  |
| 技术栈 | Node.js + TypeScript |
| 仓库地址 |  |
| 负责团队 |  |
| SLA |  |

## 2. 环境信息

### 2.1 环境列表

| 环境 | URL | 用途 | 数据库 |
|------|-----|------|--------|
| 开发 | localhost:3000 | 本地开发 | 本地 PostgreSQL |
| 预发布 | staging.xxx.com | 测试验证 | 测试数据库 |
| 生产 | api.xxx.com | 正式服务 | 生产数据库 |

### 2.2 关键配置

| 配置项 | 开发 | 预发布 | 生产 |
|--------|------|--------|------|
| NODE_ENV | development | staging | production |
| LOG_LEVEL | debug | info | info |
| PORT | 3000 | 3000 | 3000 |

## 3. 部署操作

### 3.1 日常部署

```bash
# 1. 构建镜像
docker build -t app:latest -f docker/Dockerfile .

# 2. 推送镜像
docker push registry.xxx.com/app:latest

# 3. 部署（根据实际编排工具调整）
docker compose -f docker/docker-compose.yml up -d

# 4. 验证
curl https://api.xxx.com/health
```

### 3.2 数据库迁移

```bash
# 执行迁移
npx prisma migrate deploy

# 检查迁移状态
npx prisma migrate status

# 回滚迁移（需要手动处理）
# npx prisma migrate resolve --rolled-back <migration_name>
```

### 3.3 回滚

```bash
# 1. 回滚到上一版本
docker compose down
docker tag app:previous app:latest
docker compose up -d

# 2. 验证
curl https://api.xxx.com/health
```

## 4. 健康检查

### 4.1 健康检查端点

| 端点 | 用途 | 检查内容 |
|------|------|----------|
| `GET /health` | 存活检查 | 进程运行中 |
| `GET /ready` | 就绪检查 | 数据库连接、Redis 连接 |

### 4.2 正常响应

```json
{
  "status": "ok",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "uptime": 3600,
  "checks": {
    "database": "ok",
    "redis": "ok"
  }
}
```

## 5. 监控与告警

### 5.1 关键指标

| 指标 | 说明 | 正常范围 | 告警阈值 |
|------|------|----------|----------|
| HTTP 错误率 (5xx) | 服务端错误比例 | < 0.1% | > 1% |
| API P95 延迟 | 请求响应时间 | < 200ms | > 500ms |
| CPU 使用率 | 容器 CPU | < 50% | > 80% |
| 内存使用率 | 容器内存 | < 70% | > 90% |
| 数据库连接数 | 活跃连接 | < 50 | > 80 |
| 事件循环延迟 | Node.js 阻塞 | < 10ms | > 100ms |

### 5.2 告警响应

| 级别 | 响应时间 | 通知方式 |
|------|----------|----------|
| P0 - 服务不可用 | 5 分钟内响应 | 电话 + 消息 |
| P1 - 功能严重受损 | 15 分钟内响应 | 消息 |
| P2 - 性能劣化 | 1 小时内响应 | 消息 |
| P3 - 轻微问题 | 工作时间内处理 | 消息 |

## 6. 常见故障处理

### 6.1 服务无响应

**症状：** 健康检查失败，请求超时

**排查步骤：**
1. 检查容器状态：`docker ps`
2. 查看容器日志：`docker logs <container> --tail 100`
3. 检查资源使用：`docker stats`
4. 检查数据库连接：`curl localhost:3000/ready`
5. 必要时重启：`docker compose restart app`

### 6.2 数据库连接失败

**症状：** 日志中出现 `Connection refused` 或 `ECONNREFUSED`

**排查步骤：**
1. 检查数据库服务状态
2. 检查连接字符串是否正确
3. 检查网络连通性
4. 检查连接池是否耗尽
5. 必要时重启应用

### 6.3 内存泄漏

**症状：** 内存持续增长，不回收

**排查步骤：**
1. 确认内存使用趋势
2. 检查是否有大对象未释放
3. 生成 heap snapshot：`kill -USR2 <pid>`（如集成了 heapdump）
4. 分析 snapshot
5. 临时方案：定时重启（cron job）

### 6.4 外部服务超时

**症状：** 调用第三方 API 超时

**排查步骤：**
1. 确认外部服务状态
2. 检查网络连通性
3. 查看超时配置是否合理
4. 检查是否触发了限流
5. 评估是否需要降级处理

## 7. 数据备份与恢复

### 7.1 备份策略

| 数据 | 备份方式 | 频率 | 保留时长 |
|------|----------|------|----------|
| PostgreSQL | pg_dump | 每日 | 30 天 |
| Redis | RDB 快照 | 每小时 | 7 天 |
| 文件存储 |  |  |  |

### 7.2 恢复步骤

```bash
# PostgreSQL 恢复
pg_restore -h <host> -U <user> -d <dbname> <backup_file>

# Redis 恢复
# 停止 Redis，替换 dump.rdb，启动 Redis
```

## 8. 日志查询

### 8.1 日志位置

| 环境 | 查看方式 |
|------|----------|
| 本地 | 终端标准输出 |
| Docker | `docker logs <container>` |
| 生产 | 集中日志平台 |

### 8.2 常用查询

```bash
# 查看最近错误日志
docker logs <container> 2>&1 | grep '"level":50' | tail -20

# 查看特定请求的日志
docker logs <container> 2>&1 | grep '"requestId":"xxx"'

# 实时跟踪日志
docker logs <container> -f
```

## 9. 安全操作

### 9.1 密钥轮换

- JWT Secret 轮换周期：90 天
- 数据库密码轮换周期：90 天
- 第三方 API Key 轮换：按需

### 9.2 紧急封禁

```bash
# 封禁用户
# 通过数据库操作
UPDATE users SET is_active = false WHERE id = '<user_id>';
```

## 10. 联系人

| 角色 | 姓名 | 联系方式 | 负责范围 |
|------|------|----------|----------|
| 项目负责人 |  |  |  |
| 后端开发 |  |  |  |
| 运维 |  |  |  |
| DBA |  |  |  |

## 11. 变更记录

| 日期 | 版本 | 变更内容 | 作者 |
|------|------|----------|------|
|  | 1.0 | 初始版本 |  |
