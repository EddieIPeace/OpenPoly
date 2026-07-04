# 风控原则

> **具体阈值数字不在本公开仓库**，存放在私有 `openpoly-ops` 仓库或生产环境变量。  
> 自托管用户自行管理限额，不需要平台风控。

## 什么是风控阈值

一组自动规则的边界数字：

```
如果 [指标] 在 [时间窗口] 内超过 [阈值] → [拒绝 / 排队 / 验证码 / 降速]
```

## 为何与开源分开

| 公开 | 不公开 |
|------|--------|
| 「有每日免费额度」 | 免费是 3 次还是 10 次 |
| 「有 IP 限流」 | 1 分钟几次 |
| 「有全站 GPU 上限」 | 并发是 10 还是 50 |
| 「异常会封禁」 | 封禁评分算法 |

开源代码写**机制**（从 env 读取）；生产**数值**在私有配置。

## 分层清单（ops 仓库配置）

### 账号层

- `FREE_DAILY_GENERATIONS` — 免费用户每日生成次数
- `MAX_CONCURRENT_JOBS_PER_USER` — 单用户并发任务
- `NEW_ACCOUNT_COOLDOWN_HOURS` — 新号冷却

### IP 层

- `IP_RATE_LIMIT_PER_MINUTE`
- `IP_GENERATE_PER_HOUR`
- `IP_REGISTER_PER_DAY`

### 算力层（最重要）

- `GLOBAL_GPU_CONCURRENT_MAX` — 全站 GPU 并发
- `MAX_QUEUE_LENGTH`
- `MAX_JOB_DURATION_SECONDS`
- `MAX_GPU_COST_PER_DAY_USD` — **硬熔断**
- `MAX_GPU_COST_PER_USER_DAY`

### 上传层

- `MAX_UPLOAD_BYTES`（如 10MB）
- `MAX_IMAGE_DIMENSION`
- `ALLOWED_MIME_TYPES`

### Agent 层

- `CHAT_MESSAGES_PER_MINUTE`
- `TOOL_CALLS_PER_SESSION`
- `REQUIRE_CONFIRM_ABOVE_COST` — 高成本二次确认

## 触发动作分级

| 级别 | 动作 |
|------|------|
| L0 | 记日志 |
| L1 | 排队 |
| L2 | Turnstile / CAPTCHA |
| L3 | HTTP 429 |
| L4 | 全站暂停新生成（日预算耗尽） |

**必须有 L4**。

## MVP 最小 8 条

1. 登录后才允许生成（或匿名极严：1 次/IP/天）
2. `FREE_DAILY_GENERATIONS=3`
3. `MAX_UPLOAD_BYTES=10MB`
4. `GLOBAL_GPU_CONCURRENT_MAX`（如 5）
5. `MAX_GPU_COST_PER_DAY_USD`（如 $20）
6. `IP_GENERATE_PER_HOUR`（如 5）
7. 生成前对话确认
8. Cloudflare Turnstile

## 开源中的写法

```typescript
// packages/core/src/limits.ts — 机制开源
export function getLimits(env: Env) {
  return {
    freeDailyGenerations: num(env.FREE_DAILY_GENERATIONS, 3),
    maxUploadBytes: num(env.MAX_UPLOAD_BYTES, 10 * 1024 * 1024),
    globalGpuConcurrentMax: num(env.GLOBAL_GPU_CONCURRENT_MAX, 10),
    maxGpuCostPerDayUsd: num(env.MAX_GPU_COST_PER_DAY_USD, 20),
  };
}
```

## 对用户文档（RATE_LIMITS.md 原则）

- 有每日免费额度，防滥用
- 全站有每日成本上限
- 上传有大小与格式限制
- 自托管者可自行配置全部阈值（`.env.example`）
