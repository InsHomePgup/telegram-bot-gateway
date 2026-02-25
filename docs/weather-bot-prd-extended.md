# 天气 Bot 产品需求文档（扩展版）

**版本**: v2.0（基于基础版 v1.0 之上）
**状态**: 规划中
**日期**: 2026-02-25

---

## 一、产品愿景

在基础版"可交互天气助手"之上，将天气 Bot 演进为**个性化、智能化、多场景的天气信息平台**。通过 AI 增强、精细化订阅和开放扩展，让 Bot 真正成为用户出行决策的智能伙伴，而不仅仅是天气数据的搬运工。

---

## 二、功能模块总览

```
天气 Bot 扩展版
├── 多地点管理          ← 扩展基础版地点管理
├── 智能订阅系统        ← 精细化告警与推送规则
├── AI 自然语言对话     ← 超越命令，自由提问
├── 群组多用户支持      ← 群组场景独立配置
├── 出行与规划场景      ← 旅行天气、穿衣建议
├── 数据洞察           ← 天气趋势、统计摘要
└── 开放扩展接口        ← Webhook、自定义推送策略
```

---

## 三、功能详细设计

### 3.1 多地点管理

**场景**：用户需要同时关注多个城市（如家乡 + 工作城市 + 出差目的地）。

#### 命令设计

| 命令 | 格式 | 说明 |
|------|------|------|
| `/addlocation` | `/addlocation 上海 [别名]` | 添加一个关注地点，别名可选 |
| `/locations` | `/locations` | 列出所有已添加地点 |
| `/switch` | `/switch 上海` 或 `/switch 1` | 切换当前默认查询地点 |
| `/removelocation` | `/removelocation 上海` | 删除一个地点 |
| `/weather` | `/weather [地点]` | 查询指定地点（不指定则用默认） |
| `/compare` | `/compare 上海 杭州` | 对比两个城市的天气 |

#### 交互示例

```
用户: /addlocation 上海 公司
Bot:  ✅ 已添加「公司（上海）」
      当前共 2 个地点：
      1. 🏠 杭州（默认）
      2. 🏢 上海（公司）

用户: /weather 上海
Bot:  🌧 上海 · 当前天气
      温度：12°C，小雨
      ...

用户: /compare 上海 杭州
Bot:  📊 天气对比 · 2026-02-25

           上海          杭州
      温度  12°C    vs   18°C
      天气  小雨    vs   多云
      湿度  82%     vs   65%
      AQI   58      vs   42

      杭州今天更适合出行 ✈️
```

#### 数据模型

```go
type UserLocation struct {
    ID        int64
    ChatID    int64
    UserID    int64   // 私聊时为用户 ID，群组时为 0（群组共享）
    Name      string  // 原始输入（如"上海"）
    Alias     string  // 用户别名（如"公司"）
    Latitude  float64
    Longitude float64
    IsDefault bool
    SortOrder int
}
```

---

### 3.2 智能订阅系统

**场景**：用户不满足于固定的早晚推送，希望按照自己的需求订阅特定天气事件。

#### 订阅类型

| 类型 | 触发条件 | 示例 |
|------|----------|------|
| `rain_alert` | 未来 N 小时有降雨 | "下雨前 1 小时提醒我" |
| `temp_drop` | 温度骤降超过阈值 | "温度降幅超过 8°C 时告诉我" |
| `good_weather` | 适合出行的好天气 | "周末天气好时提醒我" |
| `aqi_alert` | AQI 超过阈值 | "空气质量差时提醒我" |
| `uv_alert` | 紫外线强烈 | "需要防晒时提醒" |
| `wind_alert` | 大风预警 | "6 级以上大风提醒" |
| `daily_report` | 定时播报 | 自定义时间推送 |

#### 命令设计

```
/subscribe rain_alert --before 60min --location 上海
/subscribe temp_drop --threshold 8 --location 杭州
/subscribe daily_report --time 08:00 --locations all
/subscriptions          # 列出所有订阅
/unsubscribe <id>       # 取消订阅
```

#### 订阅规则引擎

```go
type SubscriptionRule struct {
    ID           int64
    ChatID       int64
    UserID       int64
    Type         SubscriptionType
    LocationID   int64       // 关联地点，0 = 所有地点
    Conditions   RuleConditions
    Schedule     string      // Cron 表达式（定时类）或空（事件触发类）
    Enabled      bool
    LastTriggered time.Time
    Cooldown     time.Duration // 同一告警最短间隔，防刷屏
}

type RuleConditions struct {
    MinutesBefore int     // rain_alert：提前多少分钟
    Threshold     float64 // 数值型阈值
    Operator      string  // gt | lt | gte | lte
}
```

---

### 3.3 AI 自然语言对话

**场景**：用户不想记命令，希望用自然语言提问，Bot 能理解意图并回答。

#### 支持的自然语言查询

```
用户: 明天出门要带雨伞吗？
Bot:  🌂 明天杭州下午会有阵雨（概率 70%），建议带伞。
      雨量预计不大，小到中雨，雨伞或雨衣均可。

用户: 这周末适合爬山吗？
Bot:  🏔 本周末（2月27-28日）杭州天气：
      周六：晴，20°C，风力 1-2 级，非常适合户外 ✅
      周日：多云转阴，18°C，有小雨可能 ⚠️

      建议周六出行，周日注意携带雨具。

用户: 北京现在冷吗？
Bot:  🥶 北京现在气温 -3°C，体感温度 -8°C（北风 4 级）。
      属于寒冷天气，建议穿羽绒服。
```

#### 实现方案

在现有 LLM 集成基础上，构建**意图识别 → 数据获取 → 自然语言生成**的 Pipeline：

```
用户消息
   │
   ▼
IntentClassifier（LLM）
   ├── 识别意图：weather_query / forecast / advice / comparison
   ├── 提取实体：地点、时间、查询类型
   └── 判断是否需要调用天气 API
   │
   ▼
DataFetcher
   └── 根据意图调用对应天气数据接口
   │
   ▼
ResponseGenerator（LLM）
   └── 基于天气数据生成自然语言回答
```

```go
type IntentResult struct {
    Intent    string            // weather_current | forecast | advice | compare
    Locations []string          // 提取的地点
    TimeRange TimeRange         // 时间范围
    Aspects   []string          // 关注维度：rain, temperature, uv, wind
}
```

#### 兜底策略

- 无法识别意图 → 回复"我不太理解，你可以试试 /help 查看支持的命令"
- 识别到地点但未在用户地点列表中 → 自动临时查询，提示"是否添加此地点？"

---

### 3.4 群组多用户支持

**场景**：家庭群、团队群中，不同成员有不同的关注地点和需求。

#### 模式选择

Bot 支持两种群组模式，可由群主切换：

| 模式 | 说明 |
|------|------|
| **共享模式**（默认） | 整个群组共用一套地点配置，管理员管理 |
| **个人模式** | 每个群成员可设置自己的地点，查询只返回自己的天气 |

#### 群组专属命令

```
/groupmode shared|personal    # 切换模式（群主/管理员）
/weather @张三                # 查询张三的地点天气（共享模式）
/weather                      # 查询自己地点的天气（个人模式）
/grouplocations               # 列出所有成员的地点（共享模式）
```

#### 权限控制

```
群主   → 可切换模式、管理群组地点
管理员 → 同群主
普通成员 → 管理自己的地点配置
```

---

### 3.5 出行与规划场景

**场景**：旅行前查天气、每日出行建议。

#### 5.1 旅行天气规划

```
用户: /trip 杭州 3月5日-3月10日
Bot:  ✈️ 杭州旅行天气规划（3.5 - 3.10）

      3月5日  周四  ⛅ 多云  15°C / 8°C  适合游览
      3月6日  周五  🌧 小雨  13°C / 7°C  带好雨具
      3月7日  周六  ☀️ 晴    18°C / 10°C 最佳户外日 ⭐
      3月8日  周日  ☀️ 晴    20°C / 12°C 适合出行
      3月9日  周一  🌤 多云  17°C / 9°C  较好
      3月10日 周二  🌧 中雨  12°C / 6°C  室内活动为主

      💡 最佳游览日：3月7-8日（晴天，温暖）
         需要带雨具：3月6日、10日
```

#### 5.2 穿衣建议

在每日推送和 `/weather` 查询时，附加智能穿衣建议：

```
Bot:  🌤 杭州今日天气
      最高 18°C / 最低 8°C，早晚温差 10°C

      👕 穿衣建议：
      上午出门：薄外套 + 长袖（8°C）
      白天：可脱外套，长袖即可（18°C）
      晚上回家：记得带外套或轻薄羽绒
```

#### 5.3 运动/户外适宜度评分

```
Bot:  🏃 今日户外活动适宜度

      跑步     ⭐⭐⭐⭐⭐  非常适合
      骑行     ⭐⭐⭐⭐☆  适合（微风）
      爬山     ⭐⭐⭐⭐☆  适合
      户外聚餐 ⭐⭐⭐☆☆  一般（下午有云）
```

---

### 3.6 数据洞察

**场景**：用户想了解近期天气趋势，或回顾某一段时间的天气。

#### 功能点

| 命令 | 说明 |
|------|------|
| `/trend` | 近 7 天温度趋势（ASCII 折线图） |
| `/stats [月份]` | 当月/指定月份天气统计摘要 |
| `/record` | 历史极值（最高温、最低温、最大降雨等） |

#### ASCII 趋势图示例

```
用户: /trend
Bot:  📈 杭州近 7 天最高温度趋势

      25° │                    ·
      22° │              ·  ·
      19° │        ·  ·
      16° │  ·  ·
      13° │
          └─────────────────────
           2/19 2/20 2/21 2/22 2/23 2/24 2/25

      平均：19°C  最高：24°C（2/24）  最低：15°C（2/19）
```

#### 月度统计示例

```
用户: /stats
Bot:  📊 杭州 2月天气统计（截至 2/25）

      晴天    8天  ████████░░░░░░░░░░░░
      多云    9天  █████████░░░░░░░░░░░
      小雨    6天  ██████░░░░░░░░░░░░░░
      中雨    2天  ██░░░░░░░░░░░░░░░░░░

      平均气温：14.2°C
      最高气温：23°C（2/16）
      最低气温：5°C（2/3）
      总降雨量：42mm
```

---

### 3.7 开放扩展接口

**场景**：允许其他应用/服务订阅 Bot 产生的天气事件，或自定义推送逻辑。

#### Outbound Webhook

当 Bot 产生天气告警时，可向用户注册的 URL 推送事件：

```json
POST https://your-service.com/weather-hook

{
  "event": "weather_alert",
  "chat_id": 12345,
  "location": { "name": "杭州", "lat": 30.25, "lon": 120.16 },
  "alert_type": "rain_alert",
  "data": {
    "precipitation": 6.5,
    "start_time": "2026-02-25T14:00:00+08:00",
    "intensity": "moderate"
  },
  "message": "未来 1 小时内将有中雨，降水强度 6.5mm/h"
}
```

#### 自定义推送模板

用户可通过命令设置自定义的推送消息模板：

```
/settemplate morning
今天{city}的天气：{temp_high}/{temp_low}°C，{condition}。
注意：{ai_advice}
```

模板变量：`{city}`、`{temp_high}`、`{temp_low}`、`{condition}`、`{humidity}`、`{aqi}`、`{ai_advice}`

---

## 四、架构扩展方案

### 4.1 服务拆分（可选）

当功能复杂度增加，可考虑从 `weather-notifier` 中拆分：

```
weather-notifier（重命名为 weather-bot）
├── cmd/
│   └── weather-bot/main.go
└── internal/
    ├── command/        # 命令处理（基础版已有）
    ├── subscription/   # 订阅规则引擎（新增）
    ├── ai/             # 自然语言对话（新增）
    ├── insights/       # 数据洞察（新增）
    ├── geocoding/      # 地理编码（基础版已有）
    ├── weather/        # 天气数据（已有）
    ├── llm/            # LLM 客户端（已有）
    ├── scheduler/      # 调度器（已有）
    └── storage/        # 数据持久化（从 JSON 升级到 SQLite）
```

### 4.2 存储升级

| 阶段 | 方案 | 适用条件 |
|------|------|----------|
| 基础版 | JSON 文件（现有） | 单服务、少量用户 |
| 扩展版 | SQLite（内嵌） | 多用户、复杂查询，无需独立 DB 服务 |
| 大规模 | MySQL（网关已有） | 高并发、多实例部署 |

**SQLite 表结构（扩展版）：**

```sql
CREATE TABLE user_locations (
    id INTEGER PRIMARY KEY,
    chat_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL DEFAULT 0,
    name TEXT NOT NULL,
    alias TEXT,
    latitude REAL NOT NULL,
    longitude REAL NOT NULL,
    is_default INTEGER DEFAULT 0,
    sort_order INTEGER DEFAULT 0,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE subscriptions (
    id INTEGER PRIMARY KEY,
    chat_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL DEFAULT 0,
    type TEXT NOT NULL,
    location_id INTEGER,
    conditions TEXT,         -- JSON
    schedule TEXT,
    cooldown_minutes INTEGER DEFAULT 60,
    enabled INTEGER DEFAULT 1,
    last_triggered_at DATETIME,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE weather_history (
    id INTEGER PRIMARY KEY,
    location_id INTEGER NOT NULL,
    recorded_at DATETIME NOT NULL,
    temp_high REAL,
    temp_low REAL,
    temp_current REAL,
    condition TEXT,
    humidity REAL,
    aqi REAL,
    precipitation REAL,
    raw_data TEXT           -- JSON，保存完整彩云响应
);
```

### 4.3 AI 对话上下文管理

```go
type ConversationContext struct {
    ChatID      int64
    UserID      int64
    History     []Message  // 最近 N 轮对话，用于多轮理解
    DefaultLoc  *UserLocation
    LastIntent  string
    CreatedAt   time.Time
    ExpiresAt   time.Time  // 会话过期时间（如 30 分钟）
}
```

上下文存储在内存 + Redis（TTL 30 分钟），支持多轮对话：

```
用户: 明天杭州会下雨吗？
Bot:  明天下午有 60% 概率阵雨...

用户: 那上海呢？      ← 依赖上下文，知道问的是"明天的上海"
Bot:  上海明天天气...
```

---

## 五、功能路线图

### Phase 1 - 基础版（参见基础版 PRD）
> 实现命令交互、单地点管理、即时查询、定时推送

### Phase 2 - 多地点 & 精细订阅
> 实现 3.1、3.2 模块，升级存储为 SQLite

| 功能 | 优先级 | 备注 |
|------|--------|------|
| 多地点增删改查 | P0 | |
| `/compare` 城市对比 | P1 | |
| 自定义推送时间 | P0 | |
| 雨前提醒订阅 | P0 | 最高频需求 |
| 气温骤降告警 | P1 | |
| AQI 告警 | P2 | |

### Phase 3 - AI 对话
> 实现 3.3 模块，接入多轮对话

| 功能 | 优先级 | 备注 |
|------|--------|------|
| 自然语言天气问答 | P0 | |
| 出行/穿衣建议 | P1 | |
| 多轮上下文对话 | P2 | 依赖 Phase 3 P0 稳定 |

### Phase 4 - 群组 & 场景化
> 实现 3.4、3.5 模块

| 功能 | 优先级 | 备注 |
|------|--------|------|
| 群组共享模式 | P1 | |
| 群组个人模式 | P2 | |
| 旅行天气规划 | P1 | |
| 穿衣建议 | P1 | |
| 活动适宜度评分 | P2 | |

### Phase 5 - 数据洞察 & 开放能力
> 实现 3.6、3.7 模块

| 功能 | 优先级 | 备注 |
|------|--------|------|
| 近 7 天趋势图 | P1 | |
| 月度天气统计 | P2 | |
| Outbound Webhook | P2 | |
| 自定义推送模板 | P3 | |

---

## 六、技术风险与应对

| 风险 | 可能性 | 影响 | 应对方案 |
|------|--------|------|----------|
| 彩云 API 无历史数据接口 | 高 | 中 | 本地存储 `weather_history` 表自建历史 |
| LLM 意图识别误判 | 中 | 低 | 设置兜底命令，低置信度时返回命令提示 |
| 群组场景权限复杂 | 中 | 中 | 初期只做共享模式，个人模式延后 |
| SQLite 并发写入瓶颈 | 低 | 中 | WAL 模式 + 写入队列，或直接迁移 MySQL |
| 多轮对话上下文漂移 | 中 | 低 | 限制上下文长度，必要时清空重置 |

---

## 七、关键指标（KPIs）

| 指标 | 目标 |
|------|------|
| 自然语言理解准确率 | > 85%（top-3 测试用例） |
| 雨前提醒准时率 | > 90%（降雨发生前确实触发了提醒） |
| 用户平均地点数 | 2-3 个（功能被实际使用的指标） |
| 日活命令调用次数 | 基线 + 30%（交互版 vs 纯推送版） |
| 告警误报率 | < 10%（非必要打扰） |
