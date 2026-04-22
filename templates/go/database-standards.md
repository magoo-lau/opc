# 数据库规范

适用于 PostgreSQL + sqlc / GORM 技术栈。

## 表与列命名

| 规则 | 风格 | 示例 |
|------|------|------|
| 表名 | snake_case，复数 | `users`, `order_items` |
| 列名 | snake_case | `created_at`, `user_id` |
| 索引名 | `idx_表_列` | `idx_users_email` |
| 唯一索引 | `uniq_表_列` | `uniq_users_email` |

## 必有列

每张表**必须**包含以下列：

| 列名 | 类型 | 说明 |
|------|------|------|
| `id` | UUID 或 BIGSERIAL | 主键 |
| `created_at` | TIMESTAMPTZ | 创建时间，默认 `now()` |
| `updated_at` | TIMESTAMPTZ | 更新时间，默认 `now()`，触发器自动更新 |

```sql
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email       VARCHAR(255) NOT NULL,
    name        VARCHAR(100) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX uniq_users_email ON users (email);
```

## 外键

- 外键列命名：关联表名单数 + `_id`（如 `user_id`, `order_id`）
- 外键约束命名：`fk_当前表_关联表`

```sql
CREATE TABLE orders (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL REFERENCES users(id),
    total       DECIMAL(10, 2) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## 迁移管理

- 使用 [golang-migrate](https://github.com/golang-migrate/migrate) 或 [goose](https://github.com/pressly/goose) 管理迁移
- 迁移文件命名格式：`{序号}_{描述}.up.sql` / `{序号}_{描述}.down.sql`
- 迁移**必须**可逆（up 对应 down）

```
migrations/
├── 001_create_users.up.sql
├── 001_create_users.down.sql
├── 002_create_orders.up.sql
└── 002_create_orders.down.sql
```

```sql
-- 001_create_users.up.sql
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email       VARCHAR(255) NOT NULL,
    name        VARCHAR(100) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX uniq_users_email ON users (email);

-- 001_create_users.down.sql
DROP TABLE IF EXISTS users;
```

## 使用 sqlc 生成查询代码

推荐使用 [sqlc](https://sqlc.dev/) 生成类型安全的数据库查询代码，避免手写重复的 CRUD 代码。

```yaml
# sqlc.yaml
version: "2"
sql:
  - engine: "postgresql"
    queries: "queries/"
    schema: "migrations/"
    gen:
      go:
        package: "db"
        out: "internal/repository/db"
        emit_json_tags: true
        emit_prepared_queries: false
        emit_interface: true
        emit_exact_table_names: false
```

查询文件示例：

```sql
-- queries/users.sql
-- name: GetUser :one
SELECT * FROM users
WHERE id = $1;

-- name: ListUsers :many
SELECT * FROM users
ORDER BY created_at DESC
LIMIT $1 OFFSET $2;

-- name: CreateUser :one
INSERT INTO users (email, name)
VALUES ($1, $2)
RETURNING *;

-- name: UpdateUser :one
UPDATE users
SET name = $2, email = $3, updated_at = now()
WHERE id = $1
RETURNING *;

-- name: DeleteUser :exec
DELETE FROM users
WHERE id = $1;
```

## 查询规范

- 禁止 `SELECT *`（sqlc 生成的代码除外），明确列出所需列
- 大批量查询使用分页（`LIMIT` / `OFFSET` 或游标分页）
- 使用事务包裹涉及多表写的操作
- 为常用查询条件创建合适的索引
