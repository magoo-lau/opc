# Python 编码规范

## 基本原则

遵循 [PEP 8](https://peps.python.org/pep-0008/)，使用 `ruff` 作为代码检查和格式化工具。

## 命名规范

| 类型 | 风格 | 示例 |
|------|------|------|
| 变量 / 函数 / 方法 | snake_case | `user_name`, `get_user()` |
| 类 | PascalCase | `UserService`, `UserModel` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRY`, `DEFAULT_TIMEOUT` |
| 模块 / 包 | snake_case | `user_service.py`, `api/` |
| 私有属性 / 方法 | 前缀单下划线 | `_internal_cache`, `_validate()` |

## 类型注解

Python 3.10+ 语法，所有公开函数必须标注参数和返回类型。

```python
# 推荐
def get_user(user_id: int) -> User | None:
    ...

# 使用 TypeAlias 定义复杂类型
type JsonDict = dict[str, Any]
```

- 使用 `|` 替代 `Union`
- 使用内置泛型（`list[str]` 而非 `List[str]`）
- 使用 `from __future__ import annotations` 避免前向引用问题

## 异步编程

```python
# 使用 async/await，不使用回调
async def fetch_user(user_id: int) -> User:
    async with httpx.AsyncClient() as client:
        response = await client.get(f"/users/{user_id}")
        return User(**response.json())
```

- IO 操作一律使用 async
- 长时间 CPU 计算使用 `asyncio.to_thread()` 或任务队列
- 异步上下文管理器使用 `async with`

## 错误处理

```python
# 自定义异常层级
class AppError(Exception):
    """应用基础异常"""

class NotFoundError(AppError):
    """资源不存在"""

class ValidationError(AppError):
    """数据校验失败"""
```

- 禁止裸 `except:` 或 `except Exception:`
- 明确捕获具体异常类型
- 异常信息包含上下文，便于排查
- 使用 `raise ... from err` 保留异常链

```python
# 正确
try:
    result = await service.process(data)
except ValueError as e:
    raise ValidationError(f"处理数据失败: {data.id}") from e

# 错误
try:
    result = await service.process(data)
except:  # 禁止
    pass
```

## 日志

使用标准 `logging` 模块，结构化 JSON 输出。

```python
import logging
import json
from datetime import datetime

class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        log_data = {
            "timestamp": datetime.utcnow().isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)
        return json.dumps(log_data, ensure_ascii=False)
```

- 不使用 `print()` 输出信息
- 使用 `logger = logging.getLogger(__name__)` 获取模块级 logger
- 关键操作记录 `request_id` 等上下文字段

## 数据结构

使用 `dataclass` 或 Pydantic model，不使用裸字典传递业务数据。

```python
from dataclasses import dataclass, field
from pydantic import BaseModel, Field

# 简单数据容器用 dataclass
@dataclass(frozen=True)
class Address:
    city: str
    street: str
    zip_code: str

# 需要校验/序列化时用 Pydantic
class CreateUserRequest(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    email: str = Field(..., pattern=r"^[\w.-]+@[\w.-]+\.\w+$")
```

## 函数规范

- 单个函数不超过 20 行（不含注释和空行）
- 单个参数，单一职责
- 超过 3 个参数时考虑使用 dataclass/Pydantic 封装

```python
# 推荐：封装参数
@dataclass
class SearchParams:
    keyword: str
    page: int = 1
    page_size: int = 20

def search(params: SearchParams) -> list[User]:
    ...
```

## 路径处理

使用 `pathlib`，不使用 `os.path`。

```python
from pathlib import Path

# 推荐
config_path = Path("config") / "app.yaml"
data = config_path.read_text(encoding="utf-8")

# 不推荐
import os.path
config_path = os.path.join("config", "app.yaml")
```

## 字符串格式化

使用 f-string。

```python
# 推荐
message = f"用户 {user.name} 创建成功，ID: {user.id}"

# 不推荐
message = "用户 %s 创建成功" % user.name
message = "用户 {} 创建成功".format(user.name)
```
