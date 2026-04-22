# 项目目录结构

Python + FastAPI 推荐目录结构。

## 结构总览

```
app/
├── api/                    # API 路由层
│   ├── __init__.py
│   ├── deps.py             # 依赖注入（FastAPI Depends）
│   └── v1/                 # API 版本
│       ├── __init__.py
│       ├── router.py       # 汇总路由
│       ├── users.py        # 用户相关接口
│       └── auth.py         # 认证相关接口
├── core/                   # 核心配置
│   ├── __init__.py
│   ├── config.py           # 应用配置（Pydantic Settings）
│   ├── security.py         # 认证/加密工具
│   ├── exceptions.py       # 全局异常定义
│   └── middleware.py       # 中间件
├── models/                 # SQLAlchemy ORM 模型
│   ├── __init__.py
│   ├── base.py             # Base 类、公共 Mixin
│   └── user.py
├── schemas/                # Pydantic Schema（请求/响应）
│   ├── __init__.py
│   └── user.py
├── services/               # 业务逻辑层
│   ├── __init__.py
│   └── user_service.py
├── repositories/           # 数据访问层
│   ├── __init__.py
│   └── user_repository.py
├── tests/                  # 测试
│   ├── conftest.py         # 公共 fixture
│   ├── unit/               # 单元测试
│   │   └── test_user_service.py
│   ├── integration/        # 集成测试
│   │   └── test_user_repository.py
│   └── e2e/                # 端到端测试
│       └── test_user_api.py
├── main.py                 # 应用入口
└── requirements/           # 依赖管理
    ├── base.txt
    ├── dev.txt
    └── prod.txt
```

## 各层职责

| 层 | 目录 | 职责 | 依赖 |
|----|------|------|------|
| API | `api/v1/` | 路由定义、请求校验、响应格式化 | Service, Schema |
| 核心 | `core/` | 配置、安全、异常、中间件 | 无业务依赖 |
| 模型 | `models/` | 数据库表映射 | SQLAlchemy |
| Schema | `schemas/` | 请求/响应数据校验与序列化 | Pydantic |
| 服务 | `services/` | 业务逻辑编排 | Repository, Model |
| 仓库 | `repositories/` | 数据库 CRUD 操作 | Model |

## 依赖文件说明

### requirements/base.txt

```
fastapi>=0.115.0
uvicorn[standard]>=0.30.0
sqlalchemy[asyncio]>=2.0.0
asyncpg>=0.30.0
alembic>=1.13.0
pydantic>=2.0.0
pydantic-settings>=2.0.0
```

### requirements/dev.txt

```
-r base.txt
pytest>=8.0.0
pytest-asyncio>=0.24.0
pytest-cov>=5.0.0
httpx>=0.27.0
ruff>=0.5.0
mypy>=1.10.0
```

### requirements/prod.txt

```
-r base.txt
gunicorn>=22.0.0
```

## main.py 示例

```python
from fastapi import FastAPI
from app.api.v1.router import api_router
from app.core.config import settings
from app.core.middleware import setup_middleware
from app.core.exceptions import setup_exception_handlers

app = FastAPI(title=settings.APP_NAME, version=settings.APP_VERSION)

setup_middleware(app)
setup_exception_handlers(app)
app.include_router(api_router, prefix="/api/v1")


@app.get("/health")
async def health_check() -> dict[str, str]:
    return {"status": "ok"}
```

## 关键原则

- 同层模块之间不互相导入（避免循环依赖）
- 依赖方向：API → Service → Repository → Model
- `conftest.py` 提供数据库 session、测试客户端等公共 fixture
- 每个模块的 `__init__.py` 按需导出公开接口
