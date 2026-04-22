---
name: integration-testing
description: 集成测试编写，测试模块间交互和 API 接口
---

# 集成测试编写

测试模块间的交互和 API 接口，验证组件协作的正确性。

## 测试范围

### 1. API 接口测试

- 请求格式验证（参数类型、必填项）
- 响应格式验证（数据结构、字段类型）
- 状态码验证（200、400、401、404、500 等）
- 错误处理（无效输入、权限不足、服务不可用）

### 2. 数据库交互测试

- CRUD 操作的正确性
- 事务的原子性和一致性
- 并发操作的数据一致性
- 数据关联和级联操作

### 3. 第三方服务集成测试

- 使用 mock/stub 模拟外部服务响应
- 验证调用参数的正确性
- 验证超时和错误重试逻辑
- 验证降级处理策略

## 原则

### 1. 使用真实的数据库（而非 mock）

- 集成测试应使用真实的数据库实例（可以是内存数据库或测试专用实例）
- 验证真实的 SQL 查询、事务行为和数据约束
- 避免对数据库层进行 mock，否则失去了集成测试的意义

### 2. 每个测试独立（清理测试数据）

- 每个测试用例开始前清理或隔离测试数据
- 不依赖其他测试用例创建的数据
- 测试结束后清理产生的数据
- 使用事务回滚或测试数据快照实现隔离

### 3. 测试完整的请求链路

- 从 HTTP 请求入口到数据库操作再到响应返回
- 验证中间件、序列化、权限检查等所有环节
- 不跳过任何中间处理步骤

## API 测试模板

```typescript
describe('POST /api/orders', () => {
  beforeEach(async () => {
    // 准备测试数据
    await cleanDatabase();
    await seedTestData();
  });

  afterEach(async () => {
    // 清理测试数据
    await cleanDatabase();
  });

  test('should_创建订单成功_when_提交有效数据', async () => {
    // 1. 准备测试数据
    const orderData = { productId: 1, quantity: 2, userId: 100 };

    // 2. 发送请求
    const response = await request(app)
      .post('/api/orders')
      .set('Authorization', `Bearer ${validToken}`)
      .send(orderData);

    // 3. 验证响应状态码
    expect(response.status).toBe(201);

    // 4. 验证响应体结构
    expect(response.body).toMatchObject({
      id: expect.any(Number),
      productId: 1,
      quantity: 2,
      status: 'created',
    });

    // 5. 验证副作用（数据库变化）
    const order = await db.orders.findById(response.body.id);
    expect(order).toBeDefined();
    expect(order.status).toBe('created');

    // 6. 清理测试数据
    // 由 afterEach 处理
  });

  test('should_返回400_when_数量为负数', async () => {
    const response = await request(app)
      .post('/api/orders')
      .set('Authorization', `Bearer ${validToken}`)
      .send({ productId: 1, quantity: -1 });

    expect(response.status).toBe(400);
    expect(response.body.error).toContain('quantity');
  });
});
```

## 关联 Skill

- 上游：test-strategy（确定集成测试范围）
- 上游：unit-testing（单元测试已覆盖的逻辑不需要在集成测试中重复验证）
- 下游：e2e-testing（端到端验证关键流程）
- 下游：quality-gate（汇总测试结果）
