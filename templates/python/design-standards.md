# 设计规范

## SOLID 原则（Python 实践）

### 单一职责 (SRP)

每个模块 / 类只做一件事。如果类名包含 "And"，说明它承担了过多职责。

```python
# 错误：一个类做了两件事
class UserNotifier:
    def send_email(self, user: User, message: str) -> None: ...
    def send_sms(self, user: User, message: str) -> None: ...

# 正确：拆分为独立类
class EmailNotifier:
    def send(self, user: User, message: str) -> None: ...

class SmsNotifier:
    def send(self, user: User, message: str) -> None: ...
```

### 开闭原则 (OCP)

通过 Protocol 和多态扩展行为，不修改已有代码。

```python
from typing import Protocol

class NotificationSender(Protocol):
    async def send(self, to: str, message: str) -> None: ...

class EmailSender:
    async def send(self, to: str, message: str) -> None:
        # 邮件发送逻辑
        ...

class SmsSender:
    async def send(self, to: str, message: str) -> None:
        # 短信发送逻辑
        ...

# 新增渠道只需新增类，不修改现有代码
```

### 里氏替换 (LSP)

子类可以替换父类而不影响正确性。

```python
# 正确：所有子类行为一致
class Bird:
    def move(self) -> str: ...

class Sparrow(Bird):
    def move(self) -> str:
        return "fly"

class Penguin(Bird):
    def move(self) -> str:
        return "swim"
```

### 接口隔离 (ISP)

定义小而专的 Protocol，不强迫实现不需要的方法。

```python
from typing import Protocol

class Readable(Protocol):
    def read(self, id: int) -> User: ...

class Writable(Protocol):
    def write(self, user: User) -> None: ...

# 只需要读取的模块只依赖 Readable
```

### 依赖反转 (DIP)

高层模块不依赖低层实现，两者都依赖抽象。

```python
from typing import Protocol

class UserRepository(Protocol):
    async def get_by_id(self, user_id: int) -> User | None: ...
    async def save(self, user: User) -> None: ...

class UserService:
    def __init__(self, repo: UserRepository) -> None:
        self._repo = repo

    async def get_user(self, user_id: int) -> User:
        user = await self._repo.get_by_id(user_id)
        if user is None:
            raise NotFoundError(f"用户不存在: {user_id}")
        return user
```

## DRY / KISS

- **DRY**：复制三次以上就抽象，但不过早抽象
- **KISS**：优先选择最简单可行的方案，能用函数解决就不用类，能用标准库就不用第三方包

```python
# 简单场景：用函数
def format_currency(amount: float, currency: str = "CNY") -> str:
    return f"{currency} {amount:,.2f}"

# 复杂场景（多策略、有状态）：才用类
class CurrencyFormatter:
    def __init__(self, locale: str = "zh_CN") -> None:
        self._locale = locale
    ...
```

## Protocol 定义接口

使用 `typing.Protocol` 定义抽象接口，而非 `abc.ABC`（除非需要默认实现）。

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Cache(Protocol):
    async def get(self, key: str) -> str | None: ...
    async def set(self, key: str, value: str, ttl: int = 3600) -> None: ...
    async def delete(self, key: str) -> None: ...
```

## 依赖注入

### 构造函数注入（推荐）

```python
class UserService:
    def __init__(
        self,
        user_repo: UserRepository,
        cache: Cache,
        logger: logging.Logger,
    ) -> None:
        self._repo = user_repo
        self._cache = cache
        self._logger = logger
```

### 使用 dependency-injector（大型项目）

```python
from dependency_injector import containers, providers
from dependency_injector.wiring import Provide, inject

class Container(containers.DeclarativeContainer):
    config = providers.Configuration()
    db_session = providers.Singleton(SessionLocal)
    user_repo = providers.Factory(SqlAlchemyUserRepository, session=db_session)
    user_service = providers.Factory(UserService, repo=user_repo)

# 在 FastAPI 中使用
@router.get("/users/{user_id}")
async def get_user(
    user_id: int,
    service: UserService = Depends(Provide[Container.user_service]),
) -> UserResponse:
    ...
```

## 分层架构

```
Router (API 层) → Service (业务层) → Repository (数据层)
```

### Router — 请求处理，不做业务逻辑

```python
@router.post("/users", response_model=UserResponse, status_code=201)
async def create_user(
    request: CreateUserRequest,
    service: UserService = Depends(get_user_service),
) -> UserResponse:
    user = await service.create_user(request)
    return UserResponse.model_validate(user)
```

### Service — 业务逻辑，不直接操作数据库

```python
class UserService:
    def __init__(self, repo: UserRepository, event_publisher: EventPublisher) -> None:
        self._repo = repo
        self._events = event_publisher

    async def create_user(self, request: CreateUserRequest) -> User:
        existing = await self._repo.get_by_email(request.email)
        if existing:
            raise ConflictError(f"邮箱已注册: {request.email}")

        user = User(name=request.name, email=request.email)
        await self._repo.save(user)
        await self._events.publish(UserCreatedEvent(user_id=user.id))
        return user
```

### Repository — 数据访问，不包含业务逻辑

```python
class SqlAlchemyUserRepository(UserRepository):
    def __init__(self, session: AsyncSession) -> None:
        self._session = session

    async def get_by_email(self, email: str) -> User | None:
        stmt = select(User).where(User.email == email, User.deleted_at.is_(None))
        result = await self._session.execute(stmt)
        return result.scalar_one_or_none()

    async def save(self, user: User) -> None:
        self._session.add(user)
        await self._session.flush()
```
