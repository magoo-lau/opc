# 运维手册：{项目名}

> 版本：1.0
> 作者：
> 日期：

## 1. 服务概述

| 项目 | 值 |
|------|------|
| 服务名称 |  |
| 技术栈 | Java 17 + Spring Boot |
| 仓库地址 |  |
| 负责团队 |  |
| SLA |  |

## 2. 环境信息

### 2.1 环境列表

| 环境 | URL | 用途 | 数据库 |
|------|-----|------|--------|
| 开发 | localhost:8080 | 本地开发 | 本地 MySQL/PostgreSQL |
| 预发布 | staging.xxx.com | 测试验证 | 测试数据库 |
| 生产 | api.xxx.com | 正式服务 | 生产数据库 |

### 2.2 关键配置

| 配置项 | 开发 | 预发布 | 生产 |
|--------|------|--------|------|
| SPRING_PROFILES_ACTIVE | dev | staging | prod |
| LOGGING_LEVEL_ROOT | DEBUG | INFO | INFO |
| SERVER_PORT | 8080 | 8080 | 8080 |
| JVM_OPTS | -Xms256m -Xmx256m | -Xms512m -Xmx512m | -Xms1g -Xmx1g |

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
curl https://api.xxx.com/actuator/health
```

### 3.2 数据库迁移

```bash
# Flyway 执行迁移（应用启动时自动执行，也可手动执行）
./mvnw flyway:migrate

# 检查迁移状态
./mvnw flyway:info

# 手动修复失败的迁移（谨慎使用）
# ./mvnw flyway:repair
```

### 3.3 回滚

```bash
# 1. 回滚到上一版本
docker compose down
docker tag app:previous app:latest
docker compose up -d

# 2. 验证
curl https://api.xxx.com/actuator/health
```

## 4. 健康检查

### 4.1 健康检查端点

| 端点 | 用途 | 检查内容 |
|------|------|----------|
| `GET /actuator/health` | 存活 + 就绪检查 | 数据库连接、Redis 连接、磁盘空间 |
| `GET /actuator/info` | 应用信息 | 版本号、构建时间 |
| `GET /actuator/metrics` | 指标数据 | JVM、HTTP 请求、数据库连接池 |

### 4.2 正常响应

```json
{
  "status": "UP",
  "components": {
    "db": { "status": "UP" },
    "redis": { "status": "UP" },
    "diskSpace": { "status": "UP" }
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
| JVM 堆内存使用率 | 堆内存占用 | < 70% | > 90% |
| 数据库连接池活跃数 | HikariCP 活跃连接 | < 最大值的 80% | > 最大值的 90% |
| GC 停顿时间 | Full GC 耗时 | < 100ms | > 500ms |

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
2. 查看容器日志：`docker logs <container> --tail 200`
3. 检查资源使用：`docker stats`
4. 检查 JVM 状态：`jstat -gcutil <pid>`
5. 必要时重启：`docker compose restart app`

### 6.2 数据库连接失败

**症状：** 日志中出现 `Connection refused` 或 `HikariPool` 连接超时

**排查步骤：**
1. 检查数据库服务状态
2. 检查连接字符串是否正确（spring.datasource.url）
3. 检查网络连通性
4. 检查连接池配置（hikari maximum-pool-size）
5. 必要时重启应用

### 6.3 内存溢出（OOM）

**症状：** 日志中出现 `java.lang.OutOfMemoryError`，容器被 OOM Kill

**排查步骤：**
1. 确认 JVM 堆内存配置是否合理
2. 检查是否存在内存泄漏（大集合未释放、缓存无限增长）
3. 生成 heap dump：`jmap -dump:format=b,file=heap.hprof <pid>`
4. 使用 MAT 或 VisualVM 分析 dump 文件
5. 临时方案：增大堆内存或定时重启

### 6.4 外部服务超时

**症状：** 调用第三方 API 超时，日志中出现 `RestTemplate` 或 `FeignClient` 超时

**排查步骤：**
1. 确认外部服务状态
2. 检查网络连通性
3. 查看超时配置是否合理（connectTimeout / readTimeout）
4. 检查是否触发了限流
5. 评估是否需要降级处理（Hystrix / Resilience4j）

## 7. 数据备份与恢复

### 7.1 备份策略

| 数据 | 备份方式 | 频率 | 保留时长 |
|------|----------|------|----------|
| MySQL | mysqldump / xtrabackup | 每日 | 30 天 |
| PostgreSQL | pg_dump | 每日 | 30 天 |
| Redis | RDB 快照 | 每小时 | 7 天 |
| 文件存储 |  |  |  |

### 7.2 恢复步骤

```bash
# MySQL 恢复
mysql -h <host> -u <user> -p <dbname> < backup_file.sql

# PostgreSQL 恢复
pg_restore -h <host> -U <user> -d <dbname> <backup_file>

# Redis 恢复
# 停止 Redis，替换 dump.rdb，启动 Redis
```

## 8. 日志查询

### 8.1 日志位置

| 环境 | 查看方式 |
|------|----------|
| 本地 | 终端标准输出 / 日志文件（logs/） |
| Docker | `docker logs <container>` |
| 生产 | 集中日志平台（ELK / Loki） |

### 8.2 常用查询

```bash
# 查看最近错误日志
docker logs <container> 2>&1 | grep 'ERROR' | tail -20

# 查看特定请求的日志（如有 requestId MDC）
docker logs <container> 2>&1 | grep 'requestId=xxx'

# 实时跟踪日志
docker logs <container> -f

# 查看 Spring Boot 启动日志
docker logs <container> 2>&1 | grep 'Started Application'
```

## 9. 安全操作

### 9.1 密钥轮换

- JWT Secret 轮换周期：90 天
- 数据库密码轮换周期：90 天
- 第三方 API Key 轮换：按需

### 9.2 紧急封禁

```sql
-- 封禁用户
UPDATE users SET is_active = 0 WHERE id = <user_id>;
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
