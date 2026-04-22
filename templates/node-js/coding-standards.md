# Node.js 编码规范

## 命名约定

| 类型 | 风格 | 示例 |
|------|------|------|
| 变量 / 函数 | camelCase | `getUserById`, `isActive` |
| 类 / 接口 / 类型 | PascalCase | `UserService`, `AppConfig` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `API_BASE_URL` |
| 文件名 | kebab-case | `user-service.ts`, `auth-middleware.ts` |

## TypeScript

- **必须**启用 strict mode（`tsconfig.json` 中 `"strict": true`）
- **禁止**使用 `any` 类型；遇到不确定类型时使用 `unknown` 并做类型守卫
- 优先使用 `interface` 定义对象形状，`type` 用于联合/交叉/工具类型
- 使用 ES Module（`import/export`），不使用 `require`

```typescript
// tsconfig.json 关键配置
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

## 异步编程

- **必须**使用 `async/await`，禁止使用回调函数
- 并发无依赖的异步操作使用 `Promise.all`
- 使用 `AbortController` 取消长时间运行的操作

```typescript
// 正确
async function fetchUserData(userId: string): Promise<User> {
  const [profile, settings] = await Promise.all([
    profileRepository.findByUserId(userId),
    settingsRepository.findByUserId(userId),
  ]);
  return { profile, settings };
}
```

## 错误处理

- 所有 `async` 调用必须用 `try/catch` 包裹
- 使用自定义 Error 类，携带错误码和上下文

```typescript
class AppError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly statusCode: number,
    public readonly context?: Record<string, unknown>,
  ) {
    super(message);
    this.name = 'AppError';
  }
}

// 使用示例
async function getUser(id: string): Promise<User> {
  try {
    const user = await userRepository.findById(id);
    if (!user) {
      throw new AppError('用户不存在', 'USER_NOT_FOUND', 404, { userId: id });
    }
    return user;
  } catch (error) {
    if (error instanceof AppError) throw error;
    throw new AppError('获取用户失败', 'USER_FETCH_FAILED', 500, { userId: id, cause: error });
  }
}
```

## 日志

- 使用结构化日志库（推荐 pino）
- 日志级别及使用场景：

| 级别 | 场景 |
|------|------|
| `debug` | 开发调试信息，生产环境不输出 |
| `info` | 关键业务流程（请求开始/完成、任务触发） |
| `warn` | 可恢复的异常情况（重试成功、降级处理） |
| `error` | 需要关注的错误（外部服务不可用、数据不一致） |

```typescript
import pino from 'pino';

const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
});

// 正确：结构化日志
logger.info({ userId, action: 'login' }, '用户登录成功');

// 错误：拼接字符串
// logger.info(`用户 ${userId} 登录成功`);
```

## 导入顺序

使用空行分隔三组导入：

```typescript
// 1. Node.js 内置模块
import fs from 'fs/promises';
import path from 'path';

// 2. 第三方模块
import express from 'express';
import { z } from 'zod';

// 3. 本地模块
import { UserService } from './user-service';
import { config } from '../config';
```

## 函数与复杂度

- 单个函数不超过 **20 行**（不含空行和注释）
- 圈复杂度不超过 **10**
- 超过时拆分为更小的函数，每个函数只做一件事
- 参数超过 3 个时使用对象参数 + 解构

```typescript
// 参数过多时使用对象
function createUser(params: {
  name: string;
  email: string;
  role: Role;
  department: string;
}): Promise<User> {
  // ...
}
```

## 导出

- 使用**命名导出**，不使用默认导出
- 原因：便于 IDE 自动补全、重命名重构、tree-shaking

```typescript
// 正确
export function getUsers(): Promise<User[]> { /* ... */ }
export class UserService { /* ... */ }

// 禁止
// export default class UserService { /* ... */ }
```
