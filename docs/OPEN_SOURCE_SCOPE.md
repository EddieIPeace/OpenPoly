# 开源范围与协议

## 三层分离

```
┌─────────────────────────────────────────┐
│  ✅ 建议开源（信任 + 生态）               │
│  Web UI、SDK、Skill/MCP、推理流水线、     │
│  隐私实现、自托管脚本、部署模板            │
└─────────────────────────────────────────┘
┌─────────────────────────────────────────┐
│  ⚠️ 半开源                               │
│  API 鉴权框架开源；风控具体数值私有         │
└─────────────────────────────────────────┘
┌─────────────────────────────────────────┐
│  🔒 建议私有                              │
│  生产密钥、风控阈值、运营后台、WAF 规则     │
└─────────────────────────────────────────┘
```

## 逐项清单

| 路径 / 内容 | 开源？ | 说明 |
|-------------|--------|------|
| `apps/web` | ✅ | 用户可验证 UI 行为 |
| `packages/privacy` | ✅ | 透明差异化核心 |
| `packages/agent-tools` | ✅ | Agent 生态依赖 |
| `packages/mcp-server` | ✅ | Cursor 等接入 |
| `skills/` | ✅ | Agent Skill 说明 |
| `services/gpu-worker` | ✅ | 推理可审计、可自托管 |
| `packages/core` 鉴权框架 | ✅ | OAuth / RBAC 结构 |
| `deploy/*` | ✅ | 无 secret 的部署配置 |
| `docs/PRIVACY.md`、`DATA_FLOW.md` | ✅ | 数据处理承诺 |
| `.env.example` | ✅ | 仅占位符 |
| 风控具体阈值 | 🔒 | 私有 ops 仓库或环境变量 |
| `apps/admin` 运营后台 | 🔒 | 私有或独立 Vercel 项目 |
| 生产 API Key | 🔒 | 永不进 Git |

## 自托管与官方云的关系

- **共用** `packages/core` + `gpu-worker`，避免「开源版缩水」
- 自托管：**无平台风控**，用户自管 GPU 与限额
- 官方云：私有 ops 仓配置防滥用与熔断

## 协议建议

| 场景 | 协议 |
|------|------|
| 主项目（防闭源竞品 SaaS） | **AGPL-3.0** |
| SDK、`skills/`（生态扩散） | **Apache-2.0**（需在 LICENSE 中写明子包例外） |
| 折中 | Monorepo 整体 AGPL；`sdk` + `skills` 单独 Apache |

## 对用户透明的承诺（写入公开文档）

- 上传内容仅用于当次生成，默认短保留（如 24h）
- **无训练数据管道** — 代码路径可核对
- 遥测默认关闭或显式 opt-in，遥测模块开源
- 第三方 GPU 仅作算力，使用开源镜像自部署
- 自托管者可完全本地运行

## 开源参考站（可对照阅读）

| 产品 | 线上 | 仓库 | 模式 |
|------|------|------|------|
| Plausible | https://plausible.io | https://github.com/plausible/analytics | 云 ≈ CE 同代码 |
| Cal.com | https://cal.com | https://github.com/calcom/cal.com | Open Core，`/ee` 企业功能 |
| PostHog | https://posthog.com | https://github.com/PostHog/posthog | MIT + `ee/` |
| Dify | https://dify.ai | https://github.com/langgenius/dify | 限制多租户转售 |
| Open3DStudio | https://open3dstudio.vercel.app | https://github.com/FishWoWater/Open3DStudio | 3D 小项目参考 |

详见 [BENCHMARKS.md](./BENCHMARKS.md)。
