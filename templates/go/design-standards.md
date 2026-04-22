# 设计规范

## Go 惯用设计原则

### 组合优于继承

Go 没有类继承，通过结构体嵌入实现复用：

```go
// 基础实体
type BaseEntity struct {
    ID        string    `json:"id"`
    CreatedAt time.Time `json:"createdAt"`
    UpdatedAt time.Time `json:"updatedAt"`
}

// 嵌入组合
type User struct {
    BaseEntity
    Email string `json:"email"`
    Name  string `json:"name"`
}
```

### 小接口

- 接口定义在使用方，而非实现方
- 接口尽量小，1-3 个方法为佳
- 单方法接口加 `-er` 后缀

```go
// 在使用方定义接口
type UserFinder interface {
    FindByID(ctx context.Context, id string) (*User, error)
}

type UserCreator interface {
    Create(ctx context.Context, user *User) error
}

// 组合接口
type UserRepository interface {
    UserFinder
    UserCreator
}
```

### 接受接口，返回结构体

```go
// 正确：参数接受接口，返回具体类型
func NewUserService(repo UserRepository) *UserService {
    return &UserService{repo: repo}
}

// 禁止：返回接口（让调用方决定需要什么接口）
// func NewUserService(repo UserRepository) UserServiceInterface { ... }
```

## 包设计

- 按领域/功能划分包，不按技术层（controller/service/dao）划分
- `internal/` 下的包不可被外部导入
- **禁止**循环依赖
- 包名简短、小写、单个单词

```
internal/
├── user/           # 用户领域
│   ├── handler.go  # HTTP handler
│   ├── service.go  # 业务逻辑
│   ├── repository.go # 数据访问接口
│   └── model.go    # 领域模型
├── order/          # 订单领域
│   ├── handler.go
│   ├── service.go
│   ├── repository.go
│   └── model.go
└── common/         # 共享工具
    ├── response.go
    └── middleware.go
```

## 错误处理设计

### 哨兵错误

包级别的预定义错误，用于判断特定错误类型：

```go
var (
    ErrNotFound      = errors.New("resource not found")
    ErrAlreadyExists = errors.New("resource already exists")
    ErrUnauthorized  = errors.New("unauthorized")
    ErrForbidden     = errors.New("forbidden")
)
```

### 自定义错误类型

携带更多上下文信息：

```go
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error: %s - %s", e.Field, e.Message)
}
```

### 错误包装

在调用链中逐层添加上下文：

```go
func (s *Service) GetUser(ctx context.Context, id string) (*User, error) {
    user, err := s.repo.FindByID(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("service.GetUser(%s): %w", id, err)
    }
    return user, nil
}
```

## 并发模式

### Worker Pool

限制并发数，避免资源耗尽：

```go
func processItems(ctx context.Context, items []Item, workers int) error {
    g, ctx := errgroup.WithContext(ctx)
    itemCh := make(chan Item)

    // 生产者
    g.Go(func() error {
        defer close(itemCh)
        for _, item := range items {
            select {
            case <-ctx.Done():
                return ctx.Err()
            case itemCh <- item:
            }
        }
        return nil
    })

    // 消费者
    for i := 0; i < workers; i++ {
        g.Go(func() error {
            for item := range itemCh {
                if err := process(ctx, item); err != nil {
                    return err
                }
            }
            return nil
        })
    }

    return g.Wait()
}
```

### Fan-in / Fan-out

多个 goroutine 并行处理后汇总结果：

```go
func fanOutIn(ctx context.Context, input []Data) ([]Result, error) {
    results := make(chan Result, len(input))
    g, ctx := errgroup.WithContext(ctx)

    for _, d := range input {
        d := d
        g.Go(func() error {
            result, err := process(ctx, d)
            if err != nil {
                return err
            }
            results <- result
            return nil
        })
    }

    go func() {
        g.Wait()
        close(results)
    }()

    if err := g.Wait(); err != nil {
        return nil, err
    }

    var out []Result
    for r := range results {
        out = append(out, r)
    }
    return out, nil
}
```

### Pipeline

数据流经多个处理阶段：

```go
func pipeline(ctx context.Context, input <-chan Raw) <-chan Output {
    stage1 := transform(ctx, input)
    stage2 := filter(ctx, stage1)
    return enrich(ctx, stage2)
}
```
