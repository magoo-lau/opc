# Stage 1: Build
FROM golang:1.22-alpine AS builder

WORKDIR /app

# 先复制依赖文件，利用 Docker 缓存
COPY go.mod go.sum ./
RUN go mod download

# 复制源代码
COPY . .

# 静态编译
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /server ./cmd/server

# Stage 2: Runtime
FROM alpine:3.19

RUN apk --no-cache add ca-certificates tzdata

WORKDIR /app

# 从 builder 阶段复制二进制文件
COPY --from=builder /server ./server

# 复制配置文件（如需要）
COPY --from=builder /app/configs ./configs

EXPOSE 8080

ENTRYPOINT ["./server"]
