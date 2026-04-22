---
name: coding-standards
description: 代码风格与编码规范检查，参照项目 docs/standards/coding-standards.md
---

# 代码风格与编码规范

## 检查项

- 命名规范
- 文件结构
- 错误处理
- 类型安全
- 日志规范
- 代码复杂度

## 命名规范

| 类型 | 风格 | 示例 |
|------|------|------|
| 变量 | camelCase | `userName`, `isActive` |
| 类/接口 | PascalCase | `UserService`, `HttpResponse` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT` |
| 文件名 | kebab-case | `user-service.ts`, `http-response.ts` |
| 函数 | camelCase | `getUserById`, `calculateTotal` |
| 数据库表/列 | snake_case | `user_accounts`, `created_at` |

## 错误处理

- **不忽略异常**：每个 catch 块都应有实际处理逻辑
- **错误信息具体**：包含足够的上下文以便排查问题
- **使用自定义错误类**：区分业务错误、系统错误、验证错误
- **错误向上传播**：在合适的层级统一处理，不要在每个层级都处理
- **不吞掉错误**：避免空 catch 块或仅打印日志后继续

## 类型安全

- 优先使用严格类型，避免 `any`
- 使用类型推断减少冗余类型标注
- 对公共 API 明确声明类型
- 使用联合类型和字面量类型约束合法值

## 日志规范

| 级别 | 使用场景 |
|------|----------|
| debug | 开发调试信息，生产环境不输出 |
| info | 关键业务流程节点（请求开始/结束、状态变更） |
| warn | 可恢复的异常情况，需要关注但不影响主流程 |
| error | 影响功能的错误，需要介入处理 |

- 不记录敏感信息（密码、令牌、个人隐私数据）
- 日志内容应包含足够的上下文（请求 ID、用户 ID、操作类型）
- 避免在循环中打日志

## 代码复杂度

- **函数长度**：不超过 20 行（不含空行和注释）
- **圈复杂度**：不超过 10
- **参数数量**：不超过 4 个，超过时使用对象参数
- **嵌套深度**：不超过 3 层
- **文件长度**：不超过 300 行

## 参照

详细规范参见项目 `docs/standards/coding-standards.md`。
