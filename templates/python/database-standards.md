# 数据库规范

适用于 PostgreSQL + SQLAlchemy / Alembic 技术栈。

## 表与列命名

| 对象 | 规则 | 示例 |
|------|------|------|
| 表名 | snake_case，复数 | `users`, `order_items` |
| 列名 | snake_case | `created_at`, `user_id` |
| 布尔列 | `is_` 或 `has_` 前缀 | `is_active`, `has_permission` |
| 外键列 | 关联表名单数 + `_id` | `user_id`, `order_id` |
| 索引 | `ix_表名_列名` | `ix_users_email` |
| 唯一约束 | `uq_表名_列名` | `uq_users_email` |

## 主键

- 默认使用自增整数 `id`
- 分布式系统或需要外部暴露时使用 UUID

```python
import uuid
from sqlalchemy import BigInteger
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import Mapped, mapped_column

# 自增整数
id: Mapped[int] = mapped_column(BigInteger, primary_key=True)

# UUID
id: Mapped[uuid.UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
```

## 必有列

每张表必须包含以下时间戳列：

```python
from datetime import datetime
from sqlalchemy import DateTime, func
from sqlalchemy.orm import Mapped, mapped_column

created_at: Mapped[datetime] = mapped_column(
    DateTime(timezone=True),
    server_default=func.now(),
)

updated_at: Mapped[datetime] = mapped_column(
    DateTime(timezone=True),
    server_default=func.now(),
    onupdate=func.now(),
)
```

可封装为 Mixin 复用：

```python
class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )
```

## 软删除

使用 `deleted_at` 列标记删除，不物理删除数据。

```python
deleted_at: Mapped[datetime | None] = mapped_column(
    DateTime(timezone=True),
    nullable=True,
    default=None,
)
```

查询时默认过滤已删除记录，可在 Repository 层统一处理。

## 模型示例

```python
from datetime import datetime
from sqlalchemy import String, Boolean, DateTime, func, Text
from sqlalchemy.orm import Mapped, mapped_column, DeclarativeBase
import uuid


class Base(DeclarativeBase):
    pass


class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )


class User(TimestampMixin, Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    deleted_at: Mapped[datetime | None] = mapped_column(
        DateTime(timezone=True), nullable=True
    )
```

## Alembic 迁移管理

- 所有数据库变更必须通过 Alembic 迁移脚本执行
- 迁移脚本纳入代码审查
- 破坏性变更（删列、改类型）必须分步执行：先添加新列 → 迁移数据 → 删除旧列
- 每次迁移提供 `upgrade()` 和 `downgrade()`

```bash
# 生成迁移
alembic revision --autogenerate -m "add users table"

# 执行迁移
alembic upgrade head

# 回滚一步
alembic downgrade -1
```

## 迁移脚本规范

```python
"""add users table

Revision ID: xxxx
"""
from alembic import op
import sqlalchemy as sa

revision = "xxxx"
down_revision = None
branch_labels = None
depends_on = None


def upgrade() -> None:
    op.create_table(
        "users",
        sa.Column("id", sa.BigInteger(), primary_key=True),
        sa.Column("name", sa.String(100), nullable=False),
        sa.Column("email", sa.String(255), nullable=False),
        sa.Column("is_active", sa.Boolean(), server_default="true"),
        sa.Column("created_at", sa.DateTime(timezone=True), server_default=sa.func.now()),
        sa.Column("updated_at", sa.DateTime(timezone=True), server_default=sa.func.now()),
        sa.Column("deleted_at", sa.DateTime(timezone=True), nullable=True),
    )
    op.create_index("ix_users_email", "users", ["email"], unique=True)


def downgrade() -> None:
    op.drop_index("ix_users_email")
    op.drop_table("users")
```
