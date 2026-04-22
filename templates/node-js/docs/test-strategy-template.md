# 测试策略文档：{项目名}

> 版本：1.0
> 作者：
> 日期：

## 1. 测试目标

<!-- 明确测试要达到的目标 -->
- 确保核心业务逻辑正确
- 防止回归
- 建立持续交付的信心

## 2. 测试分层

### 2.1 测试金字塔

```
        /  E2E 测试  \          少量，验证核心流程
       /  集成测试    \         适量，验证模块交互
      /   单元测试      \       大量，验证业务逻辑
```

### 2.2 各层定义

| 层级 | 范围 | 占比目标 | 运行频率 | 工具 |
|------|------|----------|----------|------|
| 单元测试 | 函数 / 类 方法 | 70% | 每次 commit | Vitest / Jest |
| 集成测试 | Service + Repository | 20% | 每次 commit | Vitest + 测试数据库 |
| E2E 测试 | 完整 API 调用链路 | 10% | 合并到 main 时 | Supertest |

## 3. 单元测试

### 3.1 范围

- Service 层业务逻辑（重点）
- 工具函数
- 数据校验逻辑
- 错误处理分支

### 3.2 不测试

- 第三方库的功能
- 框架本身的路由机制
- 简单的数据传递（getter/setter）

### 3.3 Mock 策略

- Repository 层使用 mock，隔离数据库
- 外部服务使用 mock
- 不 mock 被测类本身

### 3.4 示例

```typescript
// modules/user/__tests__/user-service.test.ts
import { describe, it, expect, vi } from 'vitest';
import { UserService } from '../user-service';
import type { IUserRepository } from '../types';

describe('UserService', () => {
  describe('getUser', () => {
    it('用户存在时返回用户信息', async () => {
      const mockUser = { id: '1', name: '张三', email: 'test@test.com' };
      const userRepo = { findById: vi.fn().mockResolvedValue(mockUser) } as unknown as IUserRepository;
      const service = new UserService(userRepo);

      const result = await service.getUser('1');

      expect(result).toEqual(mockUser);
      expect(userRepo.findById).toHaveBeenCalledWith('1');
    });

    it('用户不存在时抛出 NOT_FOUND 错误', async () => {
      const userRepo = { findById: vi.fn().mockResolvedValue(null) } as unknown as IUserRepository;
      const service = new UserService(userRepo);

      await expect(service.getUser('999')).rejects.toThrow('用户不存在');
    });
  });
});
```

### 3.5 命名约定

```
__tests__/
├── {module-name}.service.test.ts    # Service 层测试
├── {module-name}.controller.test.ts # Controller 层测试
└── {module-name}.repository.test.ts # Repository 层测试
```

## 4. 集成测试

### 4.1 范围

- Service + Repository 联动
- 数据库读写正确性
- 事务处理
- 中间件链路

### 4.2 测试数据库

- 使用独立的测试数据库，不与开发库共享
- 每个测试套件前清空数据（或使用事务回滚）

```typescript
// __tests__/integration/user-flow.test.ts
import { describe, it, expect, beforeAll, afterAll, beforeEach } from 'vitest';
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({
  datasources: { db: { url: process.env.TEST_DATABASE_URL } },
});

beforeEach(async () => {
  await prisma.user.deleteMany();
});

afterAll(async () => {
  await prisma.$disconnect();
});
```

## 5. E2E 测试

### 5.1 范围

- 核心业务流程（用户注册 → 登录 → 操作 → 登出）
- API 完整调用链路

### 5.2 示例

```typescript
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import { app } from '../../app';

describe('用户注册登录流程', () => {
  it('注册 → 登录 → 获取用户信息', async () => {
    // 注册
    const registerRes = await request(app)
      .post('/api/auth/register')
      .send({ email: 'test@test.com', password: 'password123', name: '张三' });
    expect(registerRes.status).toBe(201);

    // 登录
    const loginRes = await request(app)
      .post('/api/auth/login')
      .send({ email: 'test@test.com', password: 'password123' });
    expect(loginRes.status).toBe(200);
    const token = loginRes.body.data.accessToken;

    // 获取用户信息
    const profileRes = await request(app)
      .get('/api/users/me')
      .set('Authorization', `Bearer ${token}`);
    expect(profileRes.status).toBe(200);
    expect(profileRes.body.data.email).toBe('test@test.com');
  });
});
```

## 6. 覆盖率要求

| 层级 | 行覆盖率目标 | 分支覆盖率目标 |
|------|-------------|---------------|
| Service 层 | >= 80% | >= 70% |
| Controller 层 | >= 70% | >= 60% |
| Repository 层 | >= 60% | >= 50% |
| 整体 | >= 70% | >= 60% |

### 覆盖率配置

```json
// vitest.config.ts
{
  "test": {
    "coverage": {
      "provider": "v8",
      "reporter": ["text", "lcov"],
      "include": ["src/**/*.ts"],
      "exclude": ["src/**/types.ts", "src/**/*.d.ts"]
    }
  }
}
```

## 7. CI 中的测试

- **每次 commit：** 运行单元测试 + 集成测试
- **合并到 main：** 运行全量测试 + E2E 测试
- **覆盖率不达标时构建失败**

## 8. 测试执行命令

```bash
# 单元测试
npm test

# 集成测试
npm run test:integration

# E2E 测试
npm run test:e2e

# 全量测试
npm run test:all

# 覆盖率报告
npm run test:coverage
```
