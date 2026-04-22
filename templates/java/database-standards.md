# 数据库规范

> 适用于 MySQL / PostgreSQL + MyBatis / JPA (Hibernate)

## 1. 命名规范

### 1.1 表名

- snake_case，复数形式
- 使用有意义的名称，不使用缩写
- 关联表使用两个实体名的组合

| 示例 | 说明 |
|------|------|
| `users` | 用户表 |
| `order_items` | 订单明细表 |
| `user_roles` | 用户-角色关联表 |

### 1.2 列名

- snake_case
- 布尔列使用 `is_` 前缀

| 示例 | 说明 |
|------|------|
| `created_at` | 创建时间 |
| `is_deleted` | 逻辑删除标记 |
| `is_active` | 是否激活 |

### 1.3 外键命名

- 关联表名单数 + `_id`

| 示例 | 说明 |
|------|------|
| `user_id` | 关联 users 表 |
| `order_id` | 关联 orders 表 |

## 2. 必备列

每张表必须包含以下列：

| 列名 | 类型 | 说明 |
|------|------|------|
| `id` | BIGINT / VARCHAR | 主键（雪花 ID 或自增） |
| `created_at` | DATETIME / TIMESTAMP | 创建时间，默认 CURRENT_TIMESTAMP |
| `updated_at` | DATETIME / TIMESTAMP | 更新时间，自动更新 |
| `is_deleted` | TINYINT(1) | 逻辑删除标记，默认 0 |

```sql
CREATE TABLE users (
    id          BIGINT          NOT NULL COMMENT '主键',
    -- ... 业务字段 ...
    created_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_deleted  TINYINT(1)      NOT NULL DEFAULT 0 COMMENT '逻辑删除标记',
    PRIMARY KEY (id)
);
```

## 3. 主键策略

| 方案 | 适用场景 | 说明 |
|------|----------|------|
| 雪花 ID（Snowflake） | 分布式系统 | 趋势递增，包含时间戳信息 |
| 自增 ID | 单体应用 | 简单可靠 |

## 4. 索引规范

### 4.1 基本原则

- 主键默认创建索引
- 外键列必须加索引
- 高频查询条件列加索引
- 单表索引不超过 5 个
- 组合索引遵循最左前缀原则

### 4.2 索引命名

| 类型 | 命名格式 | 示例 |
|------|----------|------|
| 主键 | `pk_表名` | `pk_users` |
| 唯一索引 | `uk_表名_列名` | `uk_users_email` |
| 普通索引 | `idx_表名_列名` | `idx_users_status` |

## 5. 软删除

- 使用 `is_deleted` 字段实现逻辑删除
- 查询时默认过滤已删除记录
- JPA 配置：`@SQLDelete` + `@Where`
- MyBatis：拦截器或 SQL 片段统一处理

```java
// JPA Entity
@Entity
@Table(name = "users")
@SQLDelete(sql = "UPDATE users SET is_deleted = 1 WHERE id = ?")
@Where(clause = "is_deleted = 0")
public class User {
    // ...
}
```

## 6. 数据库迁移

- 使用 Flyway 或 Liquibase 管理数据库版本
- 迁移脚本纳入版本控制
- 命名规范（Flyway）：
  - `V{版本号}__{描述}.sql`（如 `V001__create_users_table.sql`）
  - `V{版本号}__{描述}.java`（Java 迁移）
- 禁止修改已执行的迁移脚本

```
src/main/resources/db/migration/
├── V001__create_users_table.sql
├── V002__create_orders_table.sql
├── V003__add_user_phone_column.sql
└── V004__create_order_items_table.sql
```

## 7. ORM 使用规范

### 7.1 JPA / Hibernate

- 避免 N+1 问题：使用 `@EntityGraph` 或 JOIN FETCH
- 大量数据操作使用批量处理（`spring.jpa.properties.hibernate.jdbc.batch_size`）
- 只读查询使用 `@Transactional(readOnly = true)`
- 不在 Entity 中写业务逻辑

### 7.2 MyBatis

- 使用 XML 映射文件，不使用注解 SQL（复杂查询场景）
- Mapper 接口与 XML 一一对应
- 使用 `#{}` 参数绑定，禁止 `${}`（防 SQL 注入）
- 动态 SQL 使用 `<where>`、`<if>`、`<foreach>` 标签

## 8. 字段类型选择

| 场景 | 推荐类型 | Java 类型 |
|------|----------|-----------|
| 主键 | BIGINT | Long |
| 金额 | DECIMAL(19,2) | BigDecimal |
| 短文本 | VARCHAR(255) | String |
| 长文本 | TEXT | String |
| 布尔 | TINYINT(1) | Boolean |
| 日期时间 | DATETIME / TIMESTAMP | LocalDateTime |
| 日期 | DATE | LocalDate |
| JSON | JSON (MySQL 8+) / JSONB (PostgreSQL) | String / 自定义类型 |

## 9. SQL 编写规范

- SELECT 明确列出字段名，禁止 `SELECT *`
- 大表查询必须带 LIMIT
- 避免在索引列上使用函数
- 批量插入使用批量语句
- 复杂查询优先在 SQL 层面完成，不在 Java 中二次处理
