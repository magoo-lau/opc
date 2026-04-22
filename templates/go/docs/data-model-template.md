# 数据模型：{项目名称}

## 文档信息

| 字段 | 值 |
|------|------|
| 版本 | v1.0 |
| 作者 | {作者} |
| 日期 | {日期} |

## 1. 概述

{简要描述数据模型设计思路}

## 2. ER 关系图

```
┌──────────┐       ┌──────────┐
│  users   │       │  orders  │
├──────────┤       ├──────────┤
│ id (PK)  │───┐   │ id (PK)  │
│ email    │   └──>│ user_id  │
│ name     │       │ total    │
│ password │       │ status   │
│ created  │       │ created  │
│ updated  │       │ updated  │
└──────────┘       └────┬─────┘
                        │
                        ▼
                   ┌──────────────┐
                   │ order_items  │
                   ├──────────────┤
                   │ id (PK)      │
                   │ order_id     │
                   │ product_name │
                   │ quantity     │
                   │ price        │
                   │ created      │
                   │ updated      │
                   └──────────────┘
```

## 3. 表定义

### 3.1 users — 用户表

| 列名 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK, DEFAULT gen_random_uuid() | 主键 |
| email | VARCHAR(255) | NOT NULL, UNIQUE | 邮箱 |
| name | VARCHAR(100) | NOT NULL | 用户名 |
| password | VARCHAR(255) | NOT NULL | 密码哈希 |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | 创建时间 |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | 更新时间 |

**索引**：

| 名称 | 类型 | 列 |
|------|------|------|
| uniq_users_email | UNIQUE | email |

**迁移文件**：`001_create_users.up.sql`

```sql
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email       VARCHAR(255) NOT NULL,
    name        VARCHAR(100) NOT NULL,
    password    VARCHAR(255) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX uniq_users_email ON users (email);
```

### 3.2 orders — 订单表

| 列名 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK, DEFAULT gen_random_uuid() | 主键 |
| user_id | UUID | NOT NULL, FK -> users.id | 用户 ID |
| total | DECIMAL(10,2) | NOT NULL | 订单总额 |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'pending' | 订单状态 |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | 创建时间 |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | 更新时间 |

**索引**：

| 名称 | 类型 | 列 |
|------|------|------|
| idx_orders_user_id | BTREE | user_id |
| idx_orders_status | BTREE | status |

### 3.3 {其他表}

{按照上述格式继续定义}

## 4. 枚举值定义

| 枚举 | 值 | 说明 |
|------|------|------|
| order.status | pending | 待处理 |
| order.status | paid | 已支付 |
| order.status | shipped | 已发货 |
| order.status | completed | 已完成 |
| order.status | cancelled | 已取消 |

## 5. 数据量预估

| 表 | 预估行数（6 个月） | 增长速率 |
|------|------|----------|
| users | {数量} | {速率} |
| orders | {数量} | {速率} |
