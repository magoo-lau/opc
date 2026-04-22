# 设计规范

## SOLID 原则（TypeScript 实践）

### 单一职责原则（SRP）

一个类/模块只有一个变更原因。在 TypeScript 中体现为：一个文件只导出一个主类或一组紧密相关的函数。

```typescript
// 错误：一个类处理用户管理和邮件发送
class UserService {
  async createUser() { /* ... */ }
  async sendWelcomeEmail() { /* ... */ }
}

// 正确：职责分离
class UserService {
  constructor(private readonly emailService: EmailService) {}
  async createUser() {
    const user = await this.userRepo.save(/* ... */);
    await this.emailService.sendWelcome(user.email);
    return user;
  }
}

class EmailService {
  async sendWelcome(to: string) { /* ... */ }
}
```

### 开放封闭原则（OCP）

通过接口和策略模式扩展行为，而非修改已有代码。

```typescript
interface NotificationSender {
  send(userId: string, message: string): Promise<void>;
}

class EmailSender implements NotificationSender { /* ... */ }
class SmsSender implements NotificationSender { /* ... */ }

class NotificationService {
  constructor(private readonly sender: NotificationSender) {}
  async notify(userId: string, message: string) {
    return this.sender.send(userId, message);
  }
}
```

### 里氏替换原则（LSP）

子类型必须能替换其基类型。使用接口约束行为。

```typescript
interface Logger {
  info(message: string, meta?: Record<string, unknown>): void;
  error(message: string, meta?: Record<string, unknown>): void;
}

// 任何实现 Logger 的类都可以替换使用
class PinoLogger implements Logger { /* ... */ }
class ConsoleLogger implements Logger { /* ... */ }
```

### 接口隔离原则（ISP）

客户端不应被迫依赖它不使用的接口。拆分为更小的接口。

```typescript
// 错误：臃肿接口
interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<User>;
  delete(id: string): Promise<void>;
  count(): Promise<number>;
  exportAll(): Promise<Buffer>;
}

// 正确：按职责拆分
interface UserReader {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
}

interface UserWriter {
  save(user: User): Promise<User>;
  delete(id: string): Promise<void>;
}
```

### 依赖反转原则（DIP）

高层模块不依赖低层模块，两者都依赖抽象。

```typescript
// 高层服务依赖接口而非具体实现
interface IUserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<User>;
}

class UserService {
  constructor(private readonly userRepo: IUserRepository) {}

  async getUser(id: string): Promise<User> {
    const user = await this.userRepo.findById(id);
    if (!user) throw new AppError('用户不存在', 'NOT_FOUND', 404);
    return user;
  }
}
```

## DRY（Don't Repeat Yourself）

- 同一逻辑出现 **2 次以上**时，提取为函数或类
- 提取前确认是真正的重复，而非巧合相似
- 优先提取到 `shared/utils` 或相关模块的工具文件

```typescript
// 重复代码
async function getUser(id: string) {
  const user = await repo.findById(id);
  if (!user) throw new AppError('用户不存在', 'NOT_FOUND', 404);
  return user;
}
async function getOrder(id: string) {
  const order = await repo.findById(id);
  if (!order) throw new AppError('订单不存在', 'NOT_FOUND', 404);
  return order;
}

// 提取通用逻辑
function assertFound<T>(entity: T | null, name: string, id: string): T {
  if (!entity) {
    throw new AppError(`${name}不存在`, 'NOT_FOUND', 404, { id });
  }
  return entity;
}
```

## KISS（Keep It Simple, Stupid）

- 能用简单方案就不用复杂的
- 不提前引入设计模式，等代码有明确痛点时再重构
- 优先使用内置功能而非第三方库
- 优先使用普通函数而非类（除非需要状态管理）

## 模块化

- **一个文件一个职责**
- 文件超过 200 行时考虑拆分
- 按业务模块组织代码，不按技术层组织

```
// 推荐：按业务模块
src/modules/user/
├── user.controller.ts
├── user.service.ts
├── user.repository.ts
├── user.types.ts
└── __tests__/

// 不推荐：按技术层
src/controllers/
src/services/
src/repositories/
```

## 依赖注入

- 使用**构造函数注入**，不使用全局单例或服务定位器
- 通过接口类型声明依赖，便于测试时替换 mock

```typescript
class OrderService {
  constructor(
    private readonly orderRepo: IOrderRepository,
    private readonly userRepo: IUserRepository,
    private readonly eventBus: IEventBus,
  ) {}
}
```

## 错误处理层次

按分层职责处理错误：

| 层 | 职责 |
|------|------|
| **Controller** | 捕获 Service 抛出的 AppError，转换为 HTTP 响应；校验请求参数格式 |
| **Service** | 业务逻辑校验，抛出带业务语义的 AppError；编排多个 Repository 调用 |
| **Repository** | 数据库操作的底层错误转为数据访问错误；不做业务判断 |

```typescript
// Controller 层
async function getUserHandler(req: Request, res: Response, next: NextFunction) {
  try {
    const user = await userService.getUser(req.params.id);
    res.json(user);
  } catch (error) {
    next(error); // 交给全局错误中间件
  }
}

// Service 层
async getUser(id: string): Promise<User> {
  const user = await this.userRepo.findById(id);
  if (!user) {
    throw new AppError('用户不存在', 'USER_NOT_FOUND', 404);
  }
  if (!user.isActive) {
    throw new AppError('用户已停用', 'USER_INACTIVE', 403);
  }
  return user;
}

// Repository 层
async findById(id: string): Promise<User | null> {
  try {
    return await this.prisma.user.findUnique({ where: { id } });
  } catch (error) {
    throw new AppError('数据库查询失败', 'DB_QUERY_ERROR', 500, { cause: error });
  }
}
```

## 不做 Premature Optimization

- 先写出正确的代码，性能问题出现后再优化
- 优化前必须有性能数据支撑（profiling、benchmark）
- 常见过早优化陷阱：
  - 不需要时引入缓存
  - 不需要时引入消息队列
  - 过度拆分微服务
  - 提前做数据库分库分表
