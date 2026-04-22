# 项目目录结构

Node.js + TypeScript 推荐的项目结构。

## 目录总览

```
src/
├── config/              # 配置
│   ├── index.ts         # 配置加载与校验（环境变量 → 类型安全对象）
│   └── env.ts           # 环境变量 schema（zod 校验）
│
├── modules/             # 按业务模块组织
│   └── {module}/
│       ├── controller.ts   # HTTP 路由处理
│       ├── service.ts      # 业务逻辑
│       ├── repository.ts   # 数据访问
│       ├── types.ts        # 模块类型定义
│       └── __tests__/      # 模块测试
│           ├── controller.test.ts
│           ├── service.test.ts
│           └── repository.test.ts
│
├── shared/              # 共享代码
│   ├── middleware/       # Express/Fastify 中间件
│   │   ├── error-handler.ts
│   │   ├── auth.ts
│   │   └── request-logger.ts
│   ├── utils/           # 工具函数
│   │   └── date.ts
│   ├── types/           # 全局类型定义
│   │   └── express.d.ts
│   └── errors/          # 自定义错误类
│       └── app-error.ts
│
├── app.ts               # 应用初始化（中间件注册、路由挂载）
└── server.ts            # 服务器启动（监听端口）
```

## 各目录职责说明

### config/

集中管理所有配置。环境变量通过 zod schema 校验后导出为类型安全的对象。

```typescript
// config/env.ts
import { z } from 'zod';

export const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url().optional(),
});

export type Env = z.infer<typeof envSchema>;
```

```typescript
// config/index.ts
import { envSchema } from './env';

export const config = envSchema.parse(process.env);
```

### modules/

按业务模块组织，每个模块是自包含的单元。模块之间通过 shared 代码或事件通信，避免直接引用其他模块的内部实现。

```typescript
// modules/user/user.controller.ts
import { Router } from 'express';
import { UserService } from './user-service';
import { UserRepository } from './user-repository';

const router = Router();
const userRepo = new UserRepository();
const userService = new UserService(userRepo);

router.get('/users/:id', async (req, res, next) => {
  try {
    const user = await userService.getUser(req.params.id);
    res.json(user);
  } catch (error) {
    next(error);
  }
});

export { router as userRouter };
```

### shared/

跨模块复用的代码。放入 shared 的条件：被 **2 个以上模块** 使用。

| 子目录 | 内容 |
|--------|------|
| `middleware/` | 认证、日志、错误处理等中间件 |
| `utils/` | 纯函数工具（日期格式化、字符串处理等） |
| `types/` | 全局类型扩展（如 Express Request 扩展） |
| `errors/` | 自定义错误基类 |

### app.ts

组装应用：注册全局中间件、挂载路由、注册错误处理。

```typescript
import express from 'express';
import { userRouter } from './modules/user/user-controller';
import { errorHandler } from './shared/middleware/error-handler';

const app = express();

app.use(express.json());
app.use('/api/users', userRouter);
app.use(errorHandler);

export { app };
```

### server.ts

启动 HTTP 服务器，仅负责监听端口和优雅关闭。

```typescript
import { config } from './config';
import { app } from './app';

const server = app.listen(config.PORT, () => {
  console.log(`Server running on port ${config.PORT}`);
});

process.on('SIGTERM', () => {
  server.close(() => process.exit(0));
});
```

## 根目录辅助文件

```
项目根目录/
├── tsconfig.json
├── package.json
├── .env.example          # 环境变量模板
├── .eslintrc.js
├── .prettierrc
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
└── docs/
    ├── PRD-template.md
    └── architecture-template.md
```
