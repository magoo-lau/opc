# 测试策略：{项目名称}

## 文档信息

| 字段 | 值 |
|------|------|
| 版本 | v1.0 |
| 作者 | {作者} |
| 日期 | {日期} |

## 1. 测试目标

- 保证核心业务逻辑的正确性
- 保证 API 接口行为符合规范
- 保证数据访问层与数据库交互正确
- 防止回归

## 2. 测试分层

### 测试金字塔

```
        ┌──────────┐
        │   E2E    │    少量，验证核心用户流程
        │  Tests   │
        ├──────────┤
        │Integration│    适量，验证模块间交互
        │  Tests   │
        ├──────────┤
        │  Unit    │    大量，验证业务逻辑
        │  Tests   │
        └──────────┘
```

| 层级 | 比例 | 范围 | 运行频率 |
|------|------|------|----------|
| 单元测试 | 70% | 函数/方法级别，不依赖外部服务 | 每次提交 |
| 集成测试 | 20% | 模块间交互，使用真实数据库 | 每次提交 |
| E2E 测试 | 10% | 完整用户流程 | 合并前 |

## 3. 单元测试

### 规范

- 测试文件与源文件同目录，命名为 `{source}_test.go`
- 使用标准库 `testing` 包
- 表驱动测试优先

```go
func TestUserService_GetUser(t *testing.T) {
    tests := []struct {
        name    string
        id      string
        want    *User
        wantErr error
    }{
        {
            name:    "正常获取",
            id:      "existing-id",
            want:    &User{ID: "existing-id", Name: "张三"},
            wantErr: nil,
        },
        {
            name:    "用户不存在",
            id:      "not-exist",
            want:    nil,
            wantErr: ErrNotFound,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := service.GetUser(context.Background(), tt.id)
            if !errors.Is(err, tt.wantErr) {
                t.Errorf("GetUser() error = %v, want %v", err, tt.wantErr)
                return
            }
            if !reflect.DeepEqual(got, tt.want) {
                t.Errorf("GetUser() = %v, want %v", got, tt.want)
            }
        })
    }
}
```

### Mock 策略

- 使用接口定义依赖，测试时注入 mock 实现
- 推荐工具：`gomock`、`testify/mock` 或手写 mock

```go
// 手写 mock
type mockUserRepository struct {
    users map[string]*User
}

func (m *mockUserRepository) FindByID(ctx context.Context, id string) (*User, error) {
    user, ok := m.users[id]
    if !ok {
        return nil, ErrNotFound
    }
    return user, nil
}
```

## 4. 集成测试

- 使用真实 PostgreSQL 实例（Docker）
- 每次测试使用独立数据库，测试结束清理
- 测试文件放在 `test/integration/` 目录

```go
func TestMain(m *testing.M) {
    // 启动测试数据库
    db := setupTestDB()
    defer db.Close()

    // 运行测试
    code := m.Run()
    os.Exit(code)
}
```

## 5. E2E 测试

- 使用真实 HTTP 服务器
- 验证完整的请求-响应链路
- 测试文件放在 `test/e2e/` 目录

## 6. 覆盖率要求

| 模块 | 最低覆盖率 |
|------|-----------|
| service（业务逻辑） | 80% |
| handler（HTTP 处理） | 60% |
| repository（数据访问） | 50% |

```bash
# 查看覆盖率
go test -cover ./...

# 生成覆盖率报告
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out -o coverage.html
```

## 7. CI 集成

- 每次 PR 必须通过全部测试
- 覆盖率低于阈值时 CI 失败
- 使用 `go test -race` 检测数据竞争
