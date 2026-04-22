# 测试策略文档

## 基本信息

| 项目 | 内容 |
|------|------|
| 产品名称 | |
| 版本 | |
| 作者 | |
| 更新日期 | |

## 1. 测试目标

<!-- 测试要达成的目标，覆盖率和质量标准 -->

## 2. 测试分层

### 2.1 单元测试

| 项目 | 说明 |
|------|------|
| 范围 | Service 层、工具函数 |
| 框架 | pytest + pytest-asyncio |
| Mock | unittest.mock / pytest-mock |
| 覆盖率目标 | >= 80% |
| 运行频率 | 每次提交 |

**命名规范**：`test_<模块>_<场景>_<预期结果>`

```python
# 示例
async def test_user_service_create_user_with_duplicate_email_raises_error():
    ...
```

### 2.2 集成测试

| 项目 | 说明 |
|------|------|
| 范围 | Repository 层、数据库交互 |
| 框架 | pytest + pytest-asyncio + testcontainers |
| 数据库 | 使用测试数据库或 Docker 容器 |
| 运行频率 | 每次提交 |

**关键点**：
- 每个测试用例独立事务，测试结束回滚
- 使用 fixture 初始化测试数据

### 2.3 端到端测试

| 项目 | 说明 |
|------|------|
| 范围 | API 完整流程 |
| 框架 | pytest + httpx (AsyncClient) |
| 环境 | 完整测试环境 |
| 运行频率 | 合并到 main 前 |

**关键点**：
- 覆盖核心业务场景的完整流程
- 测试认证、权限、错误处理

## 3. 测试环境

| 环境 | 用途 | 数据库 | 运行时机 |
|------|------|--------|----------|
| CI | 自动化测试 | 测试数据库 | 每次提交 |
| 本地 | 开发调试 | 本地 Docker | 开发时手动 |

## 4. 测试数据管理

### 4.1 数据准备

```python
# conftest.py
import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app

@pytest.fixture
async def client():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        yield ac

@pytest.fixture
async def auth_client(client: AsyncClient, test_user: User):
    token = create_access_token(test_user.id)
    client.headers["Authorization"] = f"Bearer {token}"
    yield client
```

### 4.2 Factory

```python
from dataclasses import dataclass

@dataclass
class UserFactory:
    name: str = "测试用户"
    email: str = "test@example.com"

    def build(self, **overrides) -> dict:
        data = {"name": self.name, "email": self.email}
        data.update(overrides)
        return data
```

## 5. 覆盖率要求

| 层级 | 最低覆盖率 |
|------|------------|
| Service | 90% |
| Repository | 80% |
| API Router | 70% |
| 总体 | 80% |

## 6. 持续集成

<!-- CI 中测试如何运行，失败如何处理 -->

## 7. 测试检查清单

- [ ] 正常路径测试
- [ ] 边界值测试
- [ ] 异常路径测试（错误输入、异常情况）
- [ ] 权限测试（未认证、无权限）
- [ ] 并发/竞态条件（如需要）
