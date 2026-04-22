# Go 项目目录结构

推荐使用 Go 标准布局：

```
├── cmd/                    # 应用入口
│   └── server/
│       └── main.go         # 程序入口，初始化并启动服务
├── internal/               # 私有代码（不可被外部导入）
│   ├── user/               # 用户领域
│   │   ├── handler.go      # HTTP handler（处理请求/响应）
│   │   ├── service.go      # 业务逻辑
│   │   ├── repository.go   # 数据访问接口
│   │   └── model.go        # 领域模型
│   ├── order/              # 订单领域
│   │   ├── handler.go
│   │   ├── service.go
│   │   ├── repository.go
│   │   └── model.go
│   └── common/             # 共享工具
│       ├── response.go     # 统一响应格式
│       ├── middleware.go    # 中间件
│       └── config.go       # 配置加载
├── pkg/                    # 可导出的公共代码
│   └── logger/             # 日志工具（可被其他项目引用）
├── api/                    # API 定义
│   └── openapi/            # OpenAPI/Swagger 规范
├── migrations/             # 数据库迁移文件
│   ├── 001_create_users.up.sql
│   ├── 001_create_users.down.sql
│   ├── 002_create_orders.up.sql
│   └── 002_create_orders.down.sql
├── queries/                # sqlc 查询文件
│   ├── users.sql
│   └── orders.sql
├── configs/                # 配置文件
│   ├── config.yaml         # 默认配置
│   └── config.prod.yaml    # 生产配置
├── test/                   # 集成测试 / E2E 测试
│   ├── integration/
│   └── e2e/
├── scripts/                # 构建/部署脚本
├── .golangci.yml           # Lint 配置
├── sqlc.yaml               # sqlc 配置
├── go.mod
├── go.sum
├── Makefile
└── Dockerfile
```

## 各目录职责

| 目录 | 职责 | 可被外部导入 |
|------|------|:------:|
| `cmd/` | 程序入口，尽量精简 | - |
| `internal/` | 私有业务代码 | 否 |
| `pkg/` | 可复用的公共库 | 是 |
| `api/` | API 接口定义（OpenAPI、Proto） | - |
| `migrations/` | 数据库迁移 | - |
| `queries/` | sqlc 查询定义 | - |
| `configs/` | 配置文件模板 | - |
| `test/` | 集成/E2E 测试 | - |

## Makefile 示例

```makefile
.PHONY: build run test lint migrate

build:
	go build -o bin/server ./cmd/server

run:
	go run ./cmd/server

test:
	go test -race -cover ./...

lint:
	golangci-lint run

generate:
	sqlc generate

migrate-up:
	migrate -path migrations -database $(DB_URL) up

migrate-down:
	migrate -path migrations -database $(DB_URL) down 1
```
