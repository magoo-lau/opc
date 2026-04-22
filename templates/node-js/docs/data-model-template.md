# 数据模型文档：{项目名}

> 版本：1.0
> 作者：
> 日期：

## 1. 概述

<!-- 简述数据模型的设计思路和核心实体关系 -->

## 2. ER 图

<!--
```mermaid
erDiagram
    USER ||--o{ ORDER : creates
    USER {
        uuid id PK
        string email UK
        string name
        boolean is_active
        datetime created_at
        datetime updated_at
    }
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER {
        uuid id PK
        uuid user_id FK
        string status
        decimal total_amount
        datetime created_at
        datetime updated_at
    }
    ORDER_ITEM {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        integer quantity
        decimal unit_price
        datetime created_at
        datetime updated_at
    }
```
-->
-->

## 3. 表结构详细设计

### 3.1 {表名}

**描述：**

| 列名 | 类型 | 约束 | 默认值 | 描述 |
|------|------|------|--------|------|
| id | UUID | PK | gen_random_uuid() | 主键 |
|  |  |  |  |  |
| created_at | TIMESTAMPTZ | NOT NULL | NOW() | 创建时间 |
| updated_at | TIMESTAMPTZ | NOT NULL | NOW() | 更新时间 |
| deleted_at | TIMESTAMPTZ | | NULL | 软删除时间 |

**索引：**

| 索引名 | 列 | 类型 | 用途 |
|--------|------|------|------|
|  |  | UNIQUE / B-Tree / GIN |  |

**外键：**

| 列 | 引用表 | 引用列 | 删除行为 |
|------|--------|--------|----------|
|  |  |  | CASCADE / SET NULL / RESTRICT |

---

<!-- 复制上方模板填写每张表 -->

## 4. 枚举值定义

### 4.1 {枚举名}

| 值 | 描述 |
|------|------|
|  |  |

## 5. 数据量预估

| 表 | 初始数据量 | 月增长 | 一年后预估 | 备注 |
|------|------------|--------|------------|------|
|  |  |  |  |  |

## 6. 数据生命周期

| 表 | 保留策略 | 归档方案 | 清理规则 |
|------|----------|----------|----------|
|  | 永久 / N 年 |  |  |

## 7. 数据迁移方案

### 7.1 初始迁移

<!-- 建表、初始数据的迁移脚本说明 -->

### 7.2 数据迁移（如有）

<!-- 从旧系统迁移数据的方案 -->
- 源系统：
- 迁移范围：
- 数据映射：
- 校验方案：

## 8. ORM 模型定义

<!-- Prisma / TypeORM 模型定义，可选 -->

```typescript
// Prisma 示例
// model User {
//   id         String   @id @default(uuid())
//   email      String   @unique
//   name       String
//   is_active  Boolean  @default(true)
//   created_at DateTime @default(now())
//   updated_at DateTime @updatedAt
//   deleted_at DateTime?
//
//   orders Order[]
// }
```

## 9. 变更记录

| 日期 | 版本 | 变更内容 | 作者 |
|------|------|----------|------|
|  | 1.0 | 初始版本 |  |
