# 天气 Bot 产品需求文档（基础版）

**版本**: v1.0
**状态**: 待开发
**日期**: 2026-02-25

---

## 一、产品概述

### 1.1 产品定位

基于现有 `weather-notifier` 服务扩展，将天气 Bot 从单向推送模式升级为**可交互的天气助手**。用户通过 Telegram 命令主动查询天气、管理地点、调整推送偏好，不再依赖管理员配置文件。

### 1.2 目标用户

- 个人用户：希望在 Telegram 中随时获取天气信息
- 小型群组：家庭、团队等有共同关注地点的群组

### 1.3 核心价值

| 价值 | 说明 |
|------|------|
| 即时查询 | 随时发命令获取当前天气和预报 |
| 主动推送 | 每天早晚定时播报，重要天气变化实时告警 |
| 自助配置 | 用户自行设置地点，无需管理员介入 |
| 自然语言 | LLM 生成的天气描述，而非枯燥的数字堆砌 |

---

## 二、功能范围

### 2.1 功能清单

| 功能模块 | 功能点 | 优先级 |
|----------|--------|--------|
| 地点管理 | 设置/查看当前地点 | P0 |
| 即时查询 | 查询当前天气 | P0 |
| 即时查询 | 查询今日/明日预报 | P0 |
| 定时推送 | 早晨天气播报 | P0 |
| 定时推送 | 晚间天气播报 | P1 |
| 天气告警 | 雨/雪/大风等突发告警 | P1 |
| 帮助 | `/help` 命令列出所有可用命令 | P0 |

### 2.2 不在本版本范围内

- 多地点切换（见扩展版）
- 自定义推送时间
- 群组多用户独立配置
- 历史天气、天气趋势图表

---

## 三、用户交互设计

### 3.1 命令列表

| 命令 | 格式 | 说明 |
|------|------|------|
| `/start` | `/start` | 欢迎引导，提示用户设置地点 |
| `/help` | `/help` | 列出所有可用命令及简介 |
| `/setlocation` | `/setlocation 北京` | 设置当前城市/地点 |
| `/location` | `/location` | 查看已设置的地点 |
| `/weather` | `/weather` | 查询当前天气 |
| `/today` | `/today` | 查询今日天气预报 |
| `/tomorrow` | `/tomorrow` | 查询明日天气预报 |

### 3.2 典型交互流程

**首次使用：**
```
用户: /start
Bot:  👋 欢迎使用天气助手！
      请先告诉我你在哪里：
      /setlocation 城市名（例如：/setlocation 上海）

用户: /setlocation 杭州
Bot:  ✅ 地点已设置为「杭州」
      发送 /weather 查看当前天气

用户: /weather
Bot:  🌤 杭州 · 当前天气
      温度：18°C（体感 16°C）
      天气：多云
      湿度：65%
      风向：东南风 3 级
      AQI：42（优）

      今日概览：高 22°C / 低 13°C，下午可能有阵雨，出门带伞～
```

**定时推送示例（早晨）：**
```
Bot:  🌅 早安，杭州今日天气

      上午：晴，15°C
      下午：多云转阵雨，最高 22°C
      夜间：小雨，最低 13°C

      💡 今天下午记得带伞，早晚温差较大注意加衣。
```

**天气告警示例：**
```
Bot:  ⚠️ 天气预警

      杭州未来 2 小时内将有中到大雨
      当前降水强度：6.5 mm/h

      请注意出行安全。
```

### 3.3 错误处理

| 场景 | Bot 回复 |
|------|----------|
| 未设置地点时查询天气 | "请先使用 `/setlocation 城市名` 设置你的地点" |
| 地点识别失败 | "未找到「XXX」，请尝试更具体的城市名（如：上海、北京朝阳区）" |
| 天气服务暂时不可用 | "天气服务暂时无法连接，请稍后重试" |

---

## 四、数据模型

### 4.1 Chat 配置

在现有 `weather-notifier` 的配置文件中，每个 Chat 对应如下数据结构：

```go
type ChatConfig struct {
    ChatID    int64  `json:"chat_id"`
    Location  string `json:"location"`  // 用户设置的地点（如"杭州"）
    Latitude  float64 `json:"latitude"` // 解析后的经纬度
    Longitude float64 `json:"longitude"`

    MorningEnabled bool   `json:"morning_enabled"`  // 默认 true
    MorningTime    string `json:"morning_time"`      // 默认 "07:30"
    EveningEnabled bool   `json:"evening_enabled"`   // 默认 true
    EveningTime    string `json:"evening_time"`      // 默认 "21:00"

    AlertEnabled   bool   `json:"alert_enabled"`     // 默认 true

    UpdatedAt      time.Time `json:"updated_at"`
}
```

### 4.2 地点解析

`/setlocation` 命令需将城市名转换为经纬度，调用链：
1. 调用地理编码 API（如高德地图 / OpenStreetMap Nominatim）将城市名解析为经纬度
2. 保存到 Chat 配置
3. 用解析到的经纬度调用彩云天气 API

---

## 五、技术实现方案

### 5.1 整体架构

```
Telegram 用户
     │  发送命令
     ▼
Telegram Bot API
     │  Webhook 推送
     ▼
Gateway Service (已有)
     │  Redis PubSub / Webhook 回调
     ▼
Weather-Notifier Service (扩展)
     ├── CommandHandler    ← 新增：解析并处理用户命令
     ├── GeocodingClient   ← 新增：城市名 → 经纬度
     ├── Scheduler         ← 已有：定时推送
     ├── WeatherClient     ← 已有：彩云天气 API
     └── LLMClient         ← 已有：AI 生成描述
```

### 5.2 消息接收方案

**推荐：HTTP Webhook（参考现有设计文档）**

在 `weather-notifier` 中启动一个 HTTP 服务，向 Gateway 注册 Webhook，接收指定 Chat 的用户消息：

```
POST http://weather-notifier:8081/webhook/messages
{
  "chat_id": 12345,
  "user_id": 67890,
  "text": "/weather"
}
```

**优势**：无需轮询，解耦合，符合现有架构设计。

### 5.3 命令处理器

```go
type CommandHandler struct {
    configStore  ChatConfigStore
    weatherSvc   WeatherService
    geocodingSvc GeocodingService
    llmSvc       LLMService
    telegramSvc  TelegramClient
}

func (h *CommandHandler) Handle(ctx context.Context, msg IncomingMessage) error {
    cmd, args := parseCommand(msg.Text)
    switch cmd {
    case "/start":        return h.handleStart(ctx, msg)
    case "/setlocation":  return h.handleSetLocation(ctx, msg, args)
    case "/weather":      return h.handleWeather(ctx, msg)
    case "/today":        return h.handleForecast(ctx, msg, 0)
    case "/tomorrow":     return h.handleForecast(ctx, msg, 1)
    case "/help":         return h.handleHelp(ctx, msg)
    }
    return nil
}
```

### 5.4 地理编码

新增 `GeocodingClient`，优先使用高德地图 API（国内覆盖好），备选 Nominatim：

```go
type GeocodingClient interface {
    Search(ctx context.Context, query string) (*Location, error)
}

type Location struct {
    Name      string
    Latitude  float64
    Longitude float64
    Country   string
}
```

---

## 六、配置项

在 `weather-notifier` 的配置文件中新增：

```yaml
command_handler:
  enabled: true
  webhook_listen_addr: ":8081"
  webhook_path: "/webhook/messages"

geocoding:
  provider: "amap"        # amap | nominatim
  amap_api_key: "${AMAP_API_KEY}"
  cache_ttl: "24h"        # 地理编码结果缓存时间
```

---

## 七、非功能性要求

| 指标 | 目标 |
|------|------|
| 命令响应延迟 | < 3 秒（含天气 API 调用） |
| 推送准时性 | 定时推送误差 < 30 秒 |
| 可用性 | 天气服务不可用时，命令有友好错误提示 |
| 地点解析成功率 | 主要城市识别率 > 95% |

---

## 八、里程碑

| 阶段 | 内容 | 目标 |
|------|------|------|
| M1 | 消息接收：Webhook 注册与命令路由 | 能收到用户消息 |
| M2 | 地点管理：`/setlocation`、`/location` | 用户可自助配置地点 |
| M3 | 即时查询：`/weather`、`/today`、`/tomorrow` | 主动查询天气 |
| M4 | 定时推送迁移：从静态配置 → 用户配置驱动 | 推送与用户设置联动 |
| M5 | 天气告警优化：接入精细化告警条件 | 告警更准确减少噪音 |

---

## 九、依赖与外部服务

| 服务 | 用途 | 备注 |
|------|------|------|
| 彩云天气 API | 实时天气、预报数据 | 已接入 |
| OpenAI 兼容 LLM | 生成自然语言天气描述 | 已接入 |
| 高德地图 API | 城市名 → 经纬度 | 需申请 Key |
| Gateway Service | 接收 Telegram 消息、发送回复 | 已有 |
