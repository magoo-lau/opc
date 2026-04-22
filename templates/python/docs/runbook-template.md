# 运维手册

## 基本信息

| 项目 | 内容 |
|------|------|
| 服务名称 | |
| 技术栈 | Python / FastAPI / PostgreSQL / Redis |
| 仓库地址 | |
| 更新日期 | |

## 1. 服务概览

### 1.1 架构说明

<!-- 简要描述服务组成和依赖关系 -->

### 1.2 关键依赖

| 依赖 | 用途 | 版本 |
|------|------|------|
| PostgreSQL | 主数据库 | |
| Redis | 缓存 / 会话 | |

## 2. 部署信息

| 环境 | 地址 | 数据库 | 配置 |
|------|------|--------|------|
| 开发 | localhost:8000 | 本地 Docker | .env |
| 预发布 | | | |
| 生产 | | | |

## 3. 日常运维

### 3.1 启动 / 停止

```bash
# 启动
docker compose -f docker/docker-compose.yml up -d

# 停止
docker compose -f docker/docker-compose.yml down

# 查看日志
docker compose -f docker/docker-compose.yml logs -f app
```

### 3.2 数据库迁移

```bash
# 查看当前版本
alembic current

# 执行迁移
alembic upgrade head

# 回滚一步
alembic downgrade -1

# 查看迁移历史
alembic history
```

### 3.3 健康检查

```bash
# 应用健康
curl http://localhost:8000/health

# 数据库连接
psql -h localhost -U postgres -d appdb -c "SELECT 1"

# Redis 连接
redis-cli -h localhost ping
```

## 4. 监控与告警

### 4.1 监控指标

| 指标 | 正常范围 | 告警阈值 |
|------|----------|----------|
| 请求延迟 P50 | < 100ms | > 500ms |
| 请求延迟 P99 | < 500ms | > 2000ms |
| 错误率 | < 0.1% | > 1% |
| 数据库连接数 | < 50 | > 80 |
| CPU 使用率 | < 50% | > 80% |
| 内存使用率 | < 70% | > 90% |

### 4.2 日志查看

```bash
# 应用日志
docker compose logs app --tail=100 -f

# 特定级别日志
docker compose logs app | grep '"level": "ERROR"'

# 特定时间段
docker compose logs app --since 1h
```

## 5. 应急处理

### 5.1 服务不可用

**现象**：接口返回 5xx 或无响应

**排查步骤**：
1. 检查服务进程是否存活：`docker compose ps`
2. 检查最近日志：`docker compose logs app --tail=200`
3. 检查数据库连接：`psql -h <host> -U <user> -d <db> -c "SELECT 1"`
4. 检查 Redis 连接：`redis-cli -h <host> ping`
5. 检查系统资源：`docker stats`

### 5.2 数据库问题

**现象**：连接超时、慢查询

**排查步骤**：
1. 查看活跃连接：`SELECT * FROM pg_stat_activity;`
2. 查看慢查询：`SELECT * FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 10;`
3. 查看锁等待：`SELECT * FROM pg_locks WHERE NOT granted;`

### 5.3 内存泄漏

**现象**：内存持续增长

**排查步骤**：
1. 查看进程内存：`docker stats`
2. 生成内存快照（如安装了 objgraph）：
   ```python
   import objgraph
   objgraph.show_most_common_types(limit=20)
   ```
3. 临时重启服务恢复

## 6. 数据备份与恢复

### 6.1 数据库备份

```bash
# 全量备份
pg_dump -h <host> -U <user> -d <db> -F c -f backup_$(date +%Y%m%d).dump

# 恢复
pg_restore -h <host> -U <user> -d <db> -c backup_20260419.dump
```

### 6.2 备份策略

| 类型 | 频率 | 保留时间 | 存储位置 |
|------|------|----------|----------|
| 全量备份 | 每日 | 30 天 | |
| 增量备份 | 每小时 | 7 天 | |

## 7. 联系人

| 角色 | 姓名 | 联系方式 |
|------|------|----------|
| 开发负责人 | | |
| 运维负责人 | | |
| 产品负责人 | | |

## 8. 变更记录

| 日期 | 变更内容 | 操作人 |
|------|----------|--------|
| | | |
