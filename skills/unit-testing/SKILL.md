---
name: unit-testing
description: 单元测试编写，覆盖核心逻辑、边界情况和异常路径
---

# 单元测试编写

编写高质量的单元测试，覆盖核心业务逻辑、边界情况和异常路径。

## 原则

### 1. 测试行为而非实现

- 测试公共接口的输入输出，而非内部实现细节
- 不依赖私有方法、内部变量或执行顺序
- 重构代码时测试不应失败（除非行为确实改变）

### 2. 每个测试只测一件事

- 一个测试只验证一个行为或一个预期结果
- 避免在一个测试中做多个不相关的断言
- 如果测试名需要用"并且"连接，说明测了多件事

### 3. AAA 模式（Arrange-Act-Assert）

```typescript
test('should_返回折扣后价格_when_用户是VIP', () => {
  // Arrange — 准备测试数据
  const user = { level: 'VIP' };
  const product = { price: 100 };

  // Act — 执行被测方法
  const result = calculatePrice(product, user);

  // Assert — 验证结果
  expect(result).toBe(80);
});
```

### 4. 测试命名

格式：`should_期望结果_when_条件`

```
should_返回空列表_when_数据库无数据
should_抛出ValidationError_when_邮箱格式不正确
should_创建订单成功_when_库存充足
```

## 覆盖要求

每个被测函数/方法需要覆盖以下场景：

| 场景类型 | 说明 | 示例 |
|---------|------|------|
| 正常路径 | 典型的成功场景 | 输入有效数据，返回正确结果 |
| 边界值 | 最小值、最大值、临界值 | 数组长度 0、1、最大值 |
| 空值/null/undefined | 缺失的输入 | 参数为 null、undefined、空字符串 |
| 错误/异常 | 预期内的错误情况 | 无效输入抛出验证错误 |
| 并发/竞态 | 如适用 | 并发请求导致的竞态条件 |

## Mock 使用原则

### 只 mock 外部依赖

```
应该 mock：               不应 mock：
- 数据库调用               - 被测类本身的方法
- 外部 API 调用            - 纯函数的计算逻辑
- 文件系统操作             - 标准库函数
- 第三方 SDK               - 同模块内的其他函数
- 发送邮件/消息
```

### Mock 数量越少越好

- 优先使用真实对象而非 mock
- 一个测试中 mock 不超过 2-3 个外部依赖
- 如果需要大量 mock，考虑重构被测代码（依赖过多）

### Mock 示例

```typescript
// 只 mock 数据库调用，业务逻辑用真实代码
const mockDb = {
  findById: vi.fn().mockResolvedValue({ id: 1, name: 'test' }),
};

test('should_返回用户信息_when_用户存在', async () => {
  const service = new UserService(mockDb);
  const result = await service.getUser(1);
  expect(result.name).toBe('test');
});
```

## 关联 Skill

- 上游：test-strategy（确定覆盖目标和范围）
- 下游：integration-testing（覆盖模块间交互）
- 下游：quality-gate（汇总测试结果）
