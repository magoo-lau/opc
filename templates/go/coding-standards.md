# Go 编码规范

## 基本原则

- 遵循 [Effective Go](https://go.dev/doc/effective_go) 及 Go 官方代码评审建议
- 代码格式化使用 `gofmt` / `goimports`，不做额外风格争论
- 简洁、可读、显式优于隐式魔法

## 命名约定

| 类型 | 风格 | 示例 |
|------|------|------|
| 导出变量/函数/类型 | PascalCase | `UserService`, `MaxRetryCount` |
| 未导出变量/函数/类型 | camelCase | `userService`, `maxRetryCount` |
| 常量 | PascalCase（导出）/ camelCase（未导出） | `MaxSize`, `defaultTimeout` |
| 接口 | 单方法加 `-er` 后缀 | `Reader`, `Writer`, `Stringer` |
| 缩写词全大写或全小写 | 视导出决定 | `HTTPClient`（导出）/ `httpClient`（未导出） |

```go
// 导出
type UserService struct { /* ... */ }
func NewUserService(repo UserRepository) *UserService { /* ... */ }

// 未导出
type userService struct { /* ... */ }

// 接口命名
type UserReader interface {
    ReadUser(ctx context.Context, id string) (*User, error)
}
```

## 错误处理

- **禁止**忽略 `error` 返回值（禁止 `_ = someFunc()`）
- 使用 `errors.Is` / `errors.As` 判断错误类型，不使用字符串匹配
- 在错误链中添加上下文信息

```go
import (
    "errors"
    "fmt"
)

// 哨兵错误
var (
    ErrUserNotFound = errors.New("user not found")
    ErrDuplicateEmail = errors.New("duplicate email")
)

// 自定义错误类型
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation failed on field %s: %s", e.Field, e.Message)
}

// 错误包装
func (s *UserService) GetUser(ctx context.Context, id string) (*User, error) {
    user, err := s.repo.FindByID(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("get user %s: %w", id, err)
    }
    return user, nil
}

// 错误判断
if errors.Is(err, ErrUserNotFound) {
    // 处理用户不存在
}
```

## context.Context

- 所有跨函数边界的函数**必须**接受 `context.Context` 作为第一个参数
- 不要在结构体中存储 `context.Context`
- 使用 `context.WithTimeout` / `context.WithCancel` 控制超时和取消

```go
// 正确
func (s *UserService) GetUser(ctx context.Context, id string) (*User, error) { /* ... */ }

// 禁止
func (s *UserService) GetUser(id string) (*User, error) { /* ... */ }
```

## 并发

- 优先使用 channel 通信，而非共享内存
- 必须使用 `sync.WaitGroup` 或 `errgroup.Group` 确保 goroutine 完成
- 使用 `context` 实现 goroutine 取消

```go
import "golang.org/x/sync/errgroup"

func (s *OrderService) ProcessOrders(ctx context.Context, orders []Order) error {
    g, ctx := errgroup.WithContext(ctx)

    for _, order := range orders {
        order := order // 捕获变量
        g.Go(func() error {
            return s.process(ctx, order)
        })
    }

    return g.Wait()
}
```

## 日志

- 使用结构化日志（Go 1.21+ 标准库 `log/slog`）
- 日志级别及使用场景：

| 级别 | 场景 |
|------|------|
| `DEBUG` | 开发调试信息，生产环境不输出 |
| `INFO` | 关键业务流程（请求开始/完成、任务触发） |
| `WARN` | 可恢复的异常情况（重试成功、降级处理） |
| `ERROR` | 需要关注的错误（外部服务不可用、数据不一致） |

```go
import "log/slog"

// 结构化日志
slog.Info("user login",
    "userId", userID,
    "ip", clientIP,
)

// 错误日志
slog.Error("failed to connect database",
    "error", err,
    "dsn", dsn,
)
```

## 函数与复杂度

- 单个函数不超过 **80 行**
- 超过时拆分为更小的函数，每个函数只做一件事
- 参数过多时使用 Option 模式或配置结构体

```go
// 参数过多时使用配置结构体
type QueryOptions struct {
    Offset int
    Limit  int
    Sort   string
    Filter map[string]string
}

func (r *UserRepository) List(ctx context.Context, opts QueryOptions) ([]*User, error) {
    // ...
}
```

## Lint 工具

必须配置并运行以下工具：

```bash
# 基础检查
go vet ./...

# 静态分析
staticcheck ./...

# 综合检查（推荐）
golangci-lint run
```

推荐的 `golangci-lint` 配置（`.golangci.yml`）：

```yaml
linters:
  enable:
    - errcheck
    - govet
    - staticcheck
    - unused
    - gosimple
    - ineffassign
    - typecheck
    - gocritic
    - gofmt
    - goimports
```
