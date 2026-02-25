# Docker 快速启动

本文档说明如何通过 Docker Compose 一键启动所有服务。

## 服务组成

执行 `docker-compose up` 后会启动以下 4 个容器：

| 容器 | 镜像 | 说明 |
|------|------|------|
| `mysql` | mysql:8.0 | 数据库，自动初始化 `telegram_gateway` 库 |
| `redis` | redis:7-alpine | 缓存与消息队列 |
| `gateway` | 本地构建 | 核心网关服务 |
| `weather-notifier` | 本地构建 | 天气通知 Bot（可选） |

Gateway 依赖 MySQL 和 Redis 的健康检查通过后才会启动，顺序由 Docker Compose 自动管理。

## 环境变量

### 必填

| 变量 | 说明 |
|------|------|
| `JWT_SECRET` | JWT 签名密钥，**最少 32 个字符** |
| `TELEGRAM_WEBHOOK_BASE_URL` | 公网 HTTPS 域名，供 Telegram 回调使用 |

### 可选（有默认值）

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `DB_PASSWORD` | `rootpass` | MySQL root 密码 |

### weather-notifier 专用（仅启动该服务时需要）

| 变量 | 说明 |
|------|------|
| `WEATHER_BOT_TOKEN` | Telegram Bot Token |
| `WEATHER_BOT_PASSWORD` | Bot 登录密码 |
| `CAIYUN_API_TOKEN` | 彩云天气 API Token |
| `LLM_API_KEY` | LLM 服务 API Key |
| `LLM_BASE_URL` | LLM API 地址（默认 `https://api.openai.com/v1`） |
| `LLM_MODEL` | 使用的模型（默认 `gpt-4`） |

## 启动步骤

### 启动全部服务

```bash
export JWT_SECRET="your-secret-key-min-32-characters-long"
export TELEGRAM_WEBHOOK_BASE_URL="https://your-domain.com"
export DB_PASSWORD="your-db-password"

# weather-notifier 所需变量
export WEATHER_BOT_TOKEN="123456789:ABCdef..."
export WEATHER_BOT_PASSWORD="your-bot-password"
export CAIYUN_API_TOKEN="your-caiyun-token"
export LLM_API_KEY="your-llm-api-key"

docker-compose up -d
```

### 仅启动核心服务（不含 weather-notifier）

```bash
export JWT_SECRET="your-secret-key-min-32-characters-long"
export TELEGRAM_WEBHOOK_BASE_URL="https://your-domain.com"

docker-compose up -d mysql redis gateway
```

### 验证服务状态

```bash
# 检查各容器状态
docker-compose ps

# 检查 gateway 健康
curl http://localhost:8080/health

# 查看日志
docker-compose logs -f gateway
```

## 服务端口

| 服务 | 端口 |
|------|------|
| HTTP API | `8080` |
| gRPC | `50051` |
| MySQL | `3306` |
| Redis | `6379` |

## 停止服务

```bash
# 停止并保留数据卷
docker-compose down

# 停止并删除所有数据（慎用）
docker-compose down -v
```

## 相关文档

- [完整部署指南](./deployment.md) - 生产环境、Kubernetes 部署
- [配置说明](./configuration.md) - 所有配置项详解
- [Getting Started](./getting-started.md) - 首次使用的初始化步骤
