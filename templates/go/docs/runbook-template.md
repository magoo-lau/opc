# 运维手册：{项目名称}

## 文档信息

| 字段 | 值 |
|------|------|
| 版本 | v1.0 |
| 作者 | {作者} |
| 日期 | {日期} |

## 1. 服务概述

| 字段 | 值 |
|------|------|
| 服务名称 | {名称} |
| 仓库地址 | {Git 仓库 URL} |
| 技术栈 | Go / PostgreSQL / Redis |
| 端口 | 8080 |
| 部署方式 | Docker |

## 2. 环境信息

| 环境 | 地址 | 数据库 | 说明 |
|------|------|--------|------|
| 开发 | localhost:8080 | localhost:5432 | 本地开发 |
| 预发布 | {地址} | {地址} | 预发布验证 |
| 生产 | {地址} | {地址} | 正式环境 |

## 3. 常用命令

### 本地开发

```bash
# 启动依赖服务
docker compose -f docker/docker-compose.yml up -d postgres redis

# 运行服务
go run ./cmd/server

# 运行测试
go test -race ./...

# 运行迁移
make migrate-up

# 回滚迁移
make migrate-down
```

### Docker

```bash
# 构建镜像
docker build -f docker/Dockerfile -t {服务名}:latest .

# 运行
docker compose -f docker/docker-compose.yml up -d

# 查看日志
docker compose -f docker/docker-compose.yml logs -f app
```

## 4. 配置说明

通过环境变量或配置文件配置：

| 变量名 | 说明 | 默认值 | 示例 |
|--------|------|--------|------|
| `DB_HOST` | 数据库主机 | localhost | postgres |
| `DB_PORT` | 数据库端口 | 5432 | 5432 |
| `DB_USER` | 数据库用户 | - | app |
| `DB_PASSWORD` | 数据库密码 | - | devpassword |
| `DB_NAME` | 数据库名称 | - | appdb |
| `REDIS_ADDR` | Redis 地址 | localhost:6379 | redis:6379 |
| `PORT` | 服务端口 | 8080 | 8080 |
| `LOG_LEVEL` | 日志级别 | info | debug |

## 5. 数据库运维

### 连接数据库

```bash
docker compose exec postgres psql -U app -d appdb
```

### 常用查询

```sql
-- 查看活跃连接
SELECT count(*) FROM pg_stat_activity WHERE state = 'active';

-- 查看慢查询
SELECT query, calls, mean_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;

-- 查看表大小
SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC;
```

### 备份与恢复

```bash
# 备份
docker compose exec postgres pg_dump -U app appdb > backup.sql

# 恢复
cat backup.sql | docker compose exec -T postgres psql -U app appdb
```

## 6. 故障排查

### 健康检查

```bash
# 检查服务状态
curl http://localhost:8080/health

# 检查数据库连接
docker compose exec postgres pg_isready -U app

# 检查 Redis 连接
docker compose exec redis redis-cli ping
```

### 常见故障

| 现象 | 可能原因 | 排查步骤 |
|------|----------|----------|
| 服务无法启动 | 端口占用 | `lsof -i :8080` 查看端口占用 |
| 数据库连接失败 | PostgreSQL 未启动 | 检查 postgres 容器状态 |
| 请求超时 | 慢查询 / 连接池满 | 查看数据库活跃连接数 |
| 内存持续增长 | goroutine 泄漏 | `pprof` 分析 goroutine 数量 |

### 性能分析

```bash
# CPU 分析
go tool pprof http://localhost:8080/debug/pprof/profile?seconds=30

# Goroutine 分析
go tool pprof http://localhost:8080/debug/pprof/goroutine

# 内存分析
go tool pprof http://localhost:8080/debug/pprof/heap
```

## 7. 告警与监控

| 告警项 | 条件 | 级别 | 处理方式 |
|--------|------|------|----------|
| 服务不可用 | 健康检查连续失败 3 次 | P1 | 重启服务，排查日志 |
| 数据库连接超时 | 连接耗时 > 5s | P1 | 检查数据库状态 |
| 错误率上升 | 5xx 比例 > 1% | P2 | 查看错误日志 |
| 磁盘使用率 | > 85% | P2 | 清理数据或扩容 |
| 内存使用率 | > 90% | P2 | 分析内存泄漏 |
