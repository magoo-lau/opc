---
name: database-standards
description: 数据库规范检查，参照项目 docs/standards/database-standards.md
---

# 数据库规范

## 检查项

- 表/列命名
- 索引策略
- 迁移规范
- 查询效率

## 表命名

- 使用 `snake_case`
- 使用复数形式（`users`, `orders`, `order_items`）
- 使用有意义的名称，避免无意义的前缀/后缀
- 关联表使用两个实体名的组合（`user_roles`, `order_products`）
- 避免使用数据库保留字

## 列命名

- 使用 `snake_case`
- 避免缩写（`created_at` 而非 `crt_dt`）
- 布尔列使用 `is_` 或 `has_` 前缀（`is_active`, `has_permission`）
- 时间列使用 `_at` 后缀（`created_at`, `updated_at`, `deleted_at`）
- 金额列使用 `_amount` 或 `_cents` 后缀
- 外键列使用关联表的单数形式（`user_id`, `order_id`）

## 索引策略

### 必选索引

- **主键索引**：每张表必须有主键
- **外键索引**：所有外键列必须建索引

### 按需索引

- **查询热点索引**：高频查询的 WHERE/JOIN/ORDER BY 列
- **组合索引**：多列联合查询时使用，注意列顺序（选择性高的在前）
- **覆盖索引**：避免回表的场景

### 避免过度索引

- 每个索引都有写入开销，不要盲目建索引
- 定期审查未使用的索引并清理

## 迁移规范

- **可回滚**：每个迁移必须提供 down 方法
- **增量变更**：每次迁移只做一件事，避免一次性大迁移
- **数据迁移与结构迁移分开**：先改结构，再迁数据
- **命名规范**：`{timestamp}_{action}_{table}` 格式
- **向后兼容**：迁移应兼容当前运行的代码版本
- **生产环境**：大表变更需考虑在线 DDL 策略

## 查询规范

- **避免 SELECT ***：明确列出需要的列
- **使用参数化查询**：防止 SQL 注入
- **N+1 问题检查**：关联查询使用 JOIN 或批量查询
- **分页查询**：大数据集必须分页
- **避免子查询嵌套过深**：必要时拆分为 CTE
- **合理使用事务**：需要原子性的操作包裹在事务中

## 参照

详细规范参见项目 `docs/standards/database-standards.md`。
