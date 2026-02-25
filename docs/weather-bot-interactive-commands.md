# Weather Bot 交互命令设计方案

本文档描述在 `weather-notifier` 服务中增加用户交互命令（`/list`、`/add`、`/switch` 等）所需的架构改造思路。

---

## 背景

`weather-notifier` 目前是一个**单向推送服务**：根据 `config.json` 中的静态配置，定时向指定 chat 发送天气播报。它没有任何接收用户消息的能力。

要支持命令交互，需要将其改造为**双向交互服务**，主要涉及以下几个层面：

1. 接收消息的机制
2. 命令路由与处理逻辑
3. 动态状态的持久化
4. 调度器的热更新支持

---

## 一、接收消息的机制

Gateway 提供三种方式供下游服务接收 Telegram 消息，各有取舍：

### 方案 A：HTTP Webhook（推荐）

Gateway 将用户消息主动 POST 到 weather-notifier 暴露的 HTTP 端点。

- weather-notifier 需要启动一个 HTTP server 监听指定端口（如 `8081`）
- 启动时调用 Gateway API 注册 webhook，指向自身地址（如 `http://weather-notifier:8081/webhook`）
- Gateway 的 webhook 投递带有 HMAC-SHA256 签名，可用于验证来源合法性
- Gateway 自带重试队列，weather-notifier 重启期间的消息不会丢失

**适合理由**：命令交互属于低频、异步场景；实现简单；不需要维护长连接状态。

### 方案 B：WebSocket 长连接

weather-notifier 主动连接 Gateway 的 `GET /api/v1/ws`，订阅目标 chat，实时接收消息推送。

- 优点：实时性好，不需要对外暴露端口
- 缺点：需要维护连接状态，处理断线重连逻辑

### 方案 C：gRPC 流式订阅

调用 Gateway 的 `StreamMessages` RPC，订阅多个 chat 的消息流。

- 优点：类型安全，性能最好
- 缺点：实现最复杂；目前 weather-notifier 使用 API Key 认证，而 gRPC 接口要求 JWT，需要额外处理认证方式

---

## 二、命令路由与处理逻辑

接收到消息后，需要新增以下业务模块：

### 命令路由器（Command Router）

负责解析消息文本，识别命令并分发给对应 handler。需要处理：

- 命令与参数的提取（如 `/add 上海 31.23 121.47`）
- 非命令消息的忽略或兜底回复
- 错误输入时的友好提示回复

### 各命令 Handler

| 命令 | 参数示例 | 逻辑 |
|------|----------|------|
| `/list` | 无 | 读取该 chat 的地点列表，格式化后发回 |
| `/add` | `<名称> <纬度> <经度>` | 校验参数合法性，追加到该 chat 的地点列表 |
| `/switch` | `<名称或序号>` | 切换当前激活地点，影响后续天气播报内容 |
| `/remove` | `<名称或序号>` | 可选，从列表中删除指定地点 |

---

## 三、状态持久化（核心问题）

当前地点配置静态写在 `config.json` 中。一旦支持 `/add`、`/switch`，地点列表就变成了**运行时动态数据**，必须持久化，否则重启后丢失。

### 选项 1：JSON 文件（推荐，改动最小）

在已有的 `data/` 目录下，为每个 chat 维护一个独立的状态文件，存储动态地点列表与当前激活地点。`config.json` 中的地点作为初始值，首次启动时写入状态文件。

```
data/
  chat_123456789_state.json   # 动态地点列表 + 当前激活地点
  chat_987654321_state.json
  weather_39.9289_116.3883.json  # 已有的天气状态文件（不变）
```

### 选项 2：嵌入式数据库（SQLite）

结构化存储，查询方便，适合后续扩展更多用户级配置（如通知偏好、语言设置等）。初期可能过度设计。

### 选项 3：复用 Gateway 的 MySQL

**不推荐**。weather-notifier 不应直接访问 Gateway 的数据库，这会破坏服务边界，造成强耦合。

---

## 四、调度器热更新

现有 Scheduler 在启动时根据 `config.json` 静态创建 cron job，不支持运行时变更。

支持 `/add` 后，新增地点需要**运行时动态注册调度任务**而不重启服务。

- `robfig/cron` 本身支持运行时 `AddFunc` / `Remove`，技术上可行
- 需要重新设计 Scheduler 的管理接口，使其支持按 chat + location 粒度的 job 注册与注销
- `/remove` 命令同理，需要能注销对应 job

---

## 五、架构变化总览

**改造前（单向推送）：**

```
config.json (静态地点)
    ↓
Scheduler → ChatHandler → TelegramClient → Gateway → Telegram
```

**改造后（双向交互）：**

```
Telegram → Gateway → Webhook POST → weather-notifier HTTP Server
                                          ↓
                                    命令路由器 (Command Router)
                                    ↙       ↓        ↘
                                /list     /add      /switch
                                            ↓
                                    动态状态文件 (data/)
                                            ↓
                                    Scheduler 热更新
                                            ↓
                              ChatHandler → TelegramClient → Gateway → Telegram
```

---

## 六、额外资源需求

相比现有架构，**不需要申请新的外部 API**。

本地调试注意事项：

- 选择 **Webhook 方案**时，Gateway 需要能访问到 weather-notifier 的 HTTP 端口。两者在同一 docker-compose 网络中不存在问题；若分开部署需确认网络互通及地址配置。
- 选择 **WebSocket 或 gRPC 方案**时，weather-notifier 主动向外连接，无端口暴露问题，本地调试更简单。

---

## 七、推荐实施路径

1. **接收机制**：选择 HTTP Webhook，改动最小，调试直观
2. **持久化**：先用 JSON 文件，快速验证交互逻辑，后续按需升级 SQLite
3. **命令顺序**：先实现 `/list`（只读，无副作用），再实现 `/add`，最后 `/switch`（涉及调度器热更新，最复杂）
4. **调度器改造**：可以最后做，初期 `/add` 后提示"下次重启生效"也是可接受的过渡方案
