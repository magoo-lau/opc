# 数据库规范

适用于 PostgreSQL / MySQL + Prisma / TypeORM。

## 命名约定

### 表名

- **snake_case**，复数形式
- 示例：`users`, `orders`, `order_items`

```sql
-- 正确
CREATE TABLE order_items (...);

-- 错误
-- CREATE TABLE OrderItem (...);
-- CREATE TABLE orderItems (...);
```

### 列名

- **snake_case**
- 示例：`created_at`, `user_id`, `first_name`

### 布尔列

- 使用 `is_` 或 `has_` 前缀
- 示例：`is_active`, `has_verified`, `is_deleted`

## 主键

- 列名统一为 `id`
- 推荐使用 UUID（v4），分布式场景使用 UUID v7；单体应用可使用自增整数

```sql
-- UUID 主键
id UUID PRIMARY KEY DEFAULT gen_random_uuid()

-- 自增整数主键
id BIGSERIAL PRIMARY KEY
```

## 必有列

每张表必须包含以下列：

| 列名 | 类型 | 说明 |
|------|------|------|
| `id` | UUID / BIGSERIAL | 主键 |
| `created_at` | TIMESTAMP WITH TIME ZONE | 创建时间，默认 `NOW()` |
| `updated_at` | TIMESTAMP WITH TIME ZONE | 更新时间，自动更新 |

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  -- ... 业务列 ...
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## 外键

- 命名规则：关联表名单数形式 + `_id`
- 示例：`user_id`（关联 users 表），`order_id`（关联 orders 表）

```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  -- ...
);
```

## 索引策略

| 场景 | 操作 |
|------|------|
| 主键 | 自动创建，无需手动添加 |
| 外键 | **必须**手动添加索引 |
| WHERE / ORDER BY 常用列 | 添加索引 |
| 多列联合查询 | 添加组合索引（列顺序按选择性从高到低） |

```sql
-- 外键索引
CREATE INDEX idx_orders_user_id ON orders(user_id);

-- 组合索引
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);
```

## 迁移规范

### 原则

- 每个迁移必须**可回滚**（提供 `up` 和 `down`）
- 增量变更，一个迁移只做一件事
- 数据迁移与结构变更分文件处理

### 文件命名

```
migrations/
├── 20240101_001_create_users_table.up.sql
├── 20240101_001_create_users_table.down.sql
├── 20240102_001_add_email_to_users.up.sql
├── 20240102_001_add_email_to_users.down.sql
├── 20240102_002_seed_user_roles.up.sql      -- 数据迁移
└── 20240102_002_seed_user_roles.down.sql
```

### Prisma 示例

```prisma
model User {
  id         String   @id @default(uuid())
  email      String   @unique
  name       String
  is_active  Boolean  @default(true)
  created_at DateTime @default(now())
  updated_at DateTime @updatedAt
  deleted_at DateTime? // 软删除

  orders Order[]
}
```

### TypeORM 示例

```typescript
@Entity('users')
export class User {
  @PrimaryColumn('uuid', { default: () => 'gen_random_uuid()' })
  id: string;

  @Column({ unique: true })
  email: string;

  @Column()
  name: string;

  @Column({ name: 'is_active', default: true })
  isActive: boolean;

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;

  @UpdateDateColumn({ name: 'updated_at' })
  updatedAt: Date;

  @DeleteDateColumn({ name: 'deleted_at' })
  deletedAt: Date | null;
}
```

## 软删除

- 使用 `deleted_at`（TIMESTAMP, nullable）标记删除
- **不使用** `is_deleted` 布尔列
- 查询时通过 ORM 的软删除功能自动过滤

```sql
-- 软删除
UPDATE users SET deleted_at = NOW() WHERE id = $1;

-- 查询时自动排除已删除记录（ORM 层面处理）
-- SELECT * FROM users WHERE deleted_at IS NULL;
```

## 查询规范

- 禁止 `SELECT *`，明确列出需要的列
- 大批量操作使用分页（`LIMIT` / `OFFSET` 或游标分页）
- 写操作使用事务包裹
- 避免 N+1 查询，使用 JOIN 或 dataloader
