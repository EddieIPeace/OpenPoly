# 项目规划文档

本目录汇总产品定位、技术架构、开源策略、定价与隐私等讨论结论，作为后续开发的参考基线。

## 文档索引

| 文档 | 内容 |
|------|------|
| [VISION.md](./VISION.md) | 产品愿景、定位、核心原则 |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | 技术架构、部署方式、仓库结构 |
| [OPEN_SOURCE_SCOPE.md](./OPEN_SOURCE_SCOPE.md) | 开源范围、协议、双仓库策略 |
| [ROADMAP.md](./ROADMAP.md) | 分阶段路线图与 MVP 范围 |
| [PRIVACY.md](./PRIVACY.md) | 面向用户的数据处理说明（规划稿） |
| [DATA_FLOW.md](./DATA_FLOW.md) | 数据流与时序图 |
| [DATA_PRIVACY.md](./DATA_PRIVACY.md) | 数据透明承诺、GPU 服务商风险 |
| [PRICING_AND_PAYMENTS.md](./PRICING_AND_PAYMENTS.md) | 定价模式、支付、Stripe 与 Agent 微支付 |
| [RISK_CONTROL.md](./RISK_CONTROL.md) | 风控原则（阈值本身在私有 ops 仓库） |
| [BENCHMARKS.md](./BENCHMARKS.md) | 对标项目与可借鉴模式 |
| [COMFYUI_REFERENCE.md](./COMFYUI_REFERENCE.md) | ComfyUI 3D 管线能力参考 |

## 快速结论

- **产品**：开源、透明的 3D 生成平台；对话式 Agent 交互；支持 Skill / MCP。
- **部署**：Vercel（编排与 Web）+ RunPod/Modal（按需 GPU）+ Neon + Upstash + Blob/R2。
- **商业**：自托管免费；官方云按透明成本计费（非隐藏抽水）；预充值余额而非每笔刷卡。
- **私有**：风控阈值与运营配置放在独立私有仓库 `*-ops`。
