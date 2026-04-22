# ---- Stage 1: Build ----
FROM python:3.12-slim AS build

WORKDIR /build

# 安装系统依赖
RUN apt-get update && \
    apt-get install -y --no-install-recommends build-essential && \
    rm -rf /var/lib/apt/lists/*

# 安装 Python 依赖到独立目录
COPY requirements/base.txt requirements/base.txt
COPY requirements/prod.txt requirements/prod.txt
RUN pip install --no-cache-dir --prefix=/install -r requirements/prod.txt

# ---- Stage 2: Production ----
FROM python:3.12-slim AS production

WORKDIR /app

# 创建非 root 用户
RUN groupadd --gid 1000 appuser && \
    useradd --uid 1000 --gid appuser --shell /bin/bash --create-home appuser

# 从 build 阶段复制依赖
COPY --from=build /install /usr/local

# 复制应用代码
COPY app/ app/

# 切换到非 root 用户
USER appuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
