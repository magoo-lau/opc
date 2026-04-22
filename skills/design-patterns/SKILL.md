---
name: design-patterns
description: 设计模式选择与应用，针对具体问题推荐合适的设计模式
---

# 设计模式选择与应用

## 概述

针对具体的设计问题，推荐合适的设计模式。重点在于"问题驱动"——先明确问题，再选择模式，避免为了用模式而用模式。

## 按问题分类推荐

### 创建型

解决对象创建过程中的问题。

#### 工厂方法

- **适用场景**：根据条件创建不同类型的对象，且创建逻辑可能变化
- **说明**：将对象创建委托给工厂方法，调用方不依赖具体类
- **代码骨架**：

```python
class PaymentFactory:
    @staticmethod
    def create(method: str) -> PaymentProcessor:
        if method == "alipay":
            return AlipayProcessor()
        elif method == "wechat":
            return WechatProcessor()
        raise ValueError(f"Unknown payment method: {method}")
```

- **注意事项**：如果只有 2-3 个类型且不会增加，简单的 if/else 就够了

#### 抽象工厂

- **适用场景**：需要创建一组相关的对象，且有多组不同的实现
- **说明**：提供一个接口来创建一系列相关对象，保证它们互相兼容
- **代码骨架**：

```python
class UIFactory(ABC):
    @abstractmethod
    def create_button(self) -> Button: ...
    @abstractmethod
    def create_input(self) -> Input: ...

class WebUIFactory(UIFactory):
    def create_button(self) -> Button:
        return WebButton()
    def create_input(self) -> Input:
        return WebInput()
```

- **注意事项**：大多数场景工厂方法就够了，不要过度抽象

#### 单例

- **适用场景**：全局只需一个实例（配置管理、连接池）
- **说明**：确保类只有一个实例，提供全局访问点
- **代码骨架**：

```python
class Config:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance._load()
        return cls._instance
```

- **注意事项**：优先使用语言内置机制（模块级变量、依赖注入），避免滥用

#### 建造者

- **适用场景**：构建复杂对象，需要分步骤设置多个参数
- **说明**：将复杂对象的构建过程与表示分离
- **代码骨架**：

```python
query = QueryBuilder()
    .select("name", "email")
    .from_table("users")
    .where("age > 18")
    .order_by("name")
    .build()
```

- **注意事项**：参数少于 5 个时，构造函数或关键字参数更简单

### 结构型

解决类和对象的组合问题。

#### 适配器

- **适用场景**：集成第三方库或遗留系统，接口不兼容时
- **说明**：将一个类的接口转换为调用方期望的接口
- **代码骨架**：

```python
class EmailServiceAdapter:
    def __init__(self, third_party_client):
        self.client = third_party_client

    def send(self, to: str, subject: str, body: str):
        # 将内部接口适配为第三方 SDK 的调用方式
        self.client.dispatch(
            recipient=to,
            title=subject,
            content=body
        )
```

- **注意事项**：适配器层要尽量薄，只做接口转换

#### 装饰器

- **适用场景**：需要动态给对象添加功能，且功能可组合
- **说明**：在不改变原对象的情况下，动态添加行为
- **代码骨架**：

```python
def with_retry(max_retries=3):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for i in range(max_retries):
                try:
                    return func(*args, **kwargs)
                except Exception:
                    if i == max_retries - 1:
                        raise
        return wrapper
    return decorator

@with_retry(max_retries=3)
def call_api(): ...
```

- **注意事项**：Python/JS 等语言有内置装饰器语法，优先使用语言特性

#### 代理

- **适用场景**：需要控制对对象的访问（延迟加载、权限控制、缓存）
- **说明**：提供一个替身来控制对原对象的访问
- **代码骨架**：

```python
class CachedRepository:
    def __init__(self, real_repo, cache):
        self.repo = real_repo
        self.cache = cache

    def get_by_id(self, id):
        cached = self.cache.get(f"item:{id}")
        if cached:
            return cached
        result = self.repo.get_by_id(id)
        self.cache.set(f"item:{id}", result)
        return result
```

- **注意事项**：确保代理和原对象实现相同接口

#### 外观

- **适用场景**：子系统复杂，需要提供简化的调用接口
- **说明**：为复杂子系统提供一个统一的高层接口
- **代码骨架**：

```python
class OrderService:
    """外观：封装下单涉及的多个子系统调用"""
    def place_order(self, user_id, items):
        order = self.order_repo.create(user_id, items)
        self.inventory.deduct(items)
        self.payment.charge(order.total)
        self.notification.send_confirmation(user_id, order.id)
        return order
```

- **注意事项**：其实就是合理的封装，不需要刻意设计

### 行为型

解决对象间的通信和职责分配问题。

#### 策略

- **适用场景**：同一操作有多种算法/策略，需要运行时切换
- **说明**：将算法封装为独立策略，通过接口调用
- **代码骨架**：

```python
class PricingStrategy(ABC):
    @abstractmethod
    def calculate(self, base_price: float) -> float: ...

class RegularPricing(PricingStrategy):
    def calculate(self, base_price): return base_price

class DiscountPricing(PricingStrategy):
    def calculate(self, base_price): return base_price * 0.8

# 使用
strategy = DiscountPricing() if user.is_vip else RegularPricing()
final_price = strategy.calculate(item.price)
```

- **注意事项**：策略数量少时，简单条件判断更直接

#### 观察者

- **适用场景**：一个对象状态变化需要通知多个依赖对象
- **说明**：定义一对多的依赖关系，状态变化自动通知
- **代码骨架**：

```python
class EventBus:
    def __init__(self):
        self._handlers = {}

    def on(self, event: str, handler):
        self._handlers.setdefault(event, []).append(handler)

    def emit(self, event: str, data=None):
        for handler in self._handlers.get(event, []):
            handler(data)

bus = EventBus()
bus.on("order.created", lambda order: send_email(order))
bus.on("order.created", lambda order: update_inventory(order))
```

- **注意事项**：优先使用语言/框架内置的事件系统

#### 命令

- **适用场景**：需要记录操作历史、支持撤销/重做、任务队列
- **说明**：将操作封装为对象，可以存储、传递、执行
- **代码骨架**：

```python
class Command(ABC):
    @abstractmethod
    def execute(self): ...
    @abstractmethod
    def undo(self): ...

class MoveFileCommand(Command):
    def __init__(self, src, dst):
        self.src, self.dst = src, dst

    def execute(self):
        shutil.move(self.src, self.dst)

    def undo(self):
        shutil.move(self.dst, self.src)
```

- **注意事项**：如果不需要撤销/重做或任务队列，不需要这个模式

#### 模板方法

- **适用场景**：多个流程有相同的步骤结构，但某些步骤的实现不同
- **说明**：在基类中定义流程骨架，子类实现具体步骤
- **代码骨架**：

```python
class DataImporter(ABC):
    def import_data(self, file_path):
        raw = self.read_file(file_path)
        parsed = self.parse(raw)
        validated = self.validate(parsed)
        self.save(validated)

    def read_file(self, path):
        # 通用读取逻辑
        ...

    @abstractmethod
    def parse(self, raw): ...

    @abstractmethod
    def validate(self, data): ...

    def save(self, data):
        # 通用保存逻辑
        ...
```

- **注意事项**：组合优于继承，考虑用策略模式替代

#### 状态机

- **适用场景**：对象有明确的状态，且状态之间有严格的转换规则
- **说明**：将状态转换逻辑集中管理，避免大量 if/else
- **代码骨架**：

```python
class OrderState(Enum):
    PENDING = "pending"
    PAID = "paid"
    SHIPPED = "shipped"
    COMPLETED = "completed"

TRANSITIONS = {
    (OrderState.PENDING, OrderState.PAID),
    (OrderState.PAID, OrderState.SHIPPED),
    (OrderState.SHIPPED, OrderState.COMPLETED),
}

class Order:
    def __init__(self):
        self.state = OrderState.PENDING

    def transition_to(self, new_state):
        if (self.state, new_state) not in TRANSITIONS:
            raise ValueError(f"Cannot go from {self.state} to {new_state}")
        self.state = new_state
```

- **注意事项**：状态少且转换简单时，用枚举 + 条件判断即可

## 使用原则

1. **先有问题，再选模式**——不要为了用模式而用模式。模式是解决问题的工具，不是设计的目标。
2. **优先使用语言内置特性**——Python 的装饰器语法、JS 的 Promise、Go 的接口等，很多模式在语言层面已有更简洁的实现。
3. **简单方案优于复杂模式**——如果不用模式也能清晰地解决问题，就不用。
4. **一人团队更注重可维护性而非灵活性**——过度设计的代码比没有模式的代码更难维护。

## 输出

针对具体问题给出设计模式建议，包含：

1. 问题描述和约束条件
2. 推荐的设计模式（可能有多个候选）
3. 选型理由
4. 代码示例骨架
5. 不推荐某模式的理由（如果有更简单的方案）

### 判断标准

回答以下问题来决定是否需要引入设计模式：

- 未来是否真的会变化？（不确定的话，就当不会）
- 简单的 if/else 能否解决？
- 语言或框架是否已有内置方案？
- 引入模式后代码是否更容易理解？

如果以上任何一个问题指向"不需要"，就不要引入。
