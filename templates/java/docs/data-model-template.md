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
        bigint id PK
        string email UK
        string name
        boolean is_active
        datetime created_at
        datetime updated_at
        boolean is_deleted
    }
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER {
        bigint id PK
        bigint user_id FK
        string status
        decimal total_amount
        datetime created_at
        datetime updated_at
        boolean is_deleted
    }
    ORDER_ITEM {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        integer quantity
        decimal unit_price
        datetime created_at
        datetime updated_at
        boolean is_deleted
    }
```
-->

## 3. 表结构详细设计

### 3.1 {表名}

**描述：**

| 列名 | 类型 | 约束 | 默认值 | 描述 |
|------|------|------|--------|------|
| id | BIGINT | PK, NOT NULL | 雪花ID | 主键 |
|  |  |  |  |  |
| created_at | DATETIME | NOT NULL | CURRENT_TIMESTAMP | 创建时间 |
| updated_at | DATETIME | NOT NULL | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |
| is_deleted | TINYINT(1) | NOT NULL | 0 | 逻辑删除标记 |

**索引：**

| 索引名 | 列 | 类型 | 用途 |
|--------|------|------|------|
|  |  | UNIQUE / B-Tree |  |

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

<!-- Flyway / Liquibase 迁移脚本说明 -->

### 7.2 数据迁移（如有）

<!-- 从旧系统迁移数据的方案 -->
- 源系统：
- 迁移范围：
- 数据映射：
- 校验方案：

## 8. ORM 模型定义

<!-- JPA Entity / MyBatis 模型定义，可选 -->

```java
// JPA Entity 示例
// @Getter
// @Entity
// @Table(name = "users")
// @SQLDelete(sql = "UPDATE users SET is_deleted = 1 WHERE id = ?")
// @Where(clause = "is_deleted = 0")
// public class User {
//     @Id
//     private Long id;
//
//     @Column(nullable = false, unique = true, length = 100)
//     private String email;
//
//     @Column(nullable = false, length = 50)
//     private String name;
//
//     @Column(name = "is_active")
//     private Boolean isActive = true;
//
//     @Column(name = "created_at", updatable = false)
//     private LocalDateTime createdAt;
//
//     @Column(name = "updated_at")
//     private LocalDateTime updatedAt;
//
//     @Column(name = "is_deleted")
//     private Boolean isDeleted = false;
//
//     @PrePersist
//     protected void onCreate() {
//         createdAt = LocalDateTime.now();
//         updatedAt = LocalDateTime.now();
//     }
//
//     @PreUpdate
//     protected void onUpdate() {
//         updatedAt = LocalDateTime.now();
//     }
// }
```

## 9. 变更记录

| 日期 | 版本 | 变更内容 | 作者 |
|------|------|----------|------|
|  | 1.0 | 初始版本 |  |
