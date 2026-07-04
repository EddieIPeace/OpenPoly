# OpenPoly

开源、透明的 3D 生成平台规划仓库。对话式 Agent 交互，支持 Skill / MCP；算力按需调用云 GPU；可完全自托管。

> 当前阶段为**规划与文档**，代码实现见 [ROADMAP.md](./docs/ROADMAP.md)。

## 文档

完整规划见 **[docs/](./docs/README.md)**：

- [产品愿景](./docs/VISION.md)
- [技术架构](./docs/ARCHITECTURE.md)
- [开源范围](./docs/OPEN_SOURCE_SCOPE.md)
- [路线图](./docs/ROADMAP.md)
- [数据隐私](./docs/DATA_PRIVACY.md)
- [定价与支付](./docs/PRICING_AND_PAYMENTS.md)
- [风控原则](./docs/RISK_CONTROL.md)
- [对标项目](./docs/BENCHMARKS.md)
- [ComfyUI 参考](./docs/COMFYUI_REFERENCE.md)

## 核心结论（TL;DR）

| 维度 | 选择 |
|------|------|
| 部署 | Vercel（Web/编排）+ RunPod（GPU）+ Neon + Upstash + Blob |
| 开源 | 核心 + 推理链 + Skill/MCP；风控阈值在私有 `openpoly-ops` |
| 定价 | 预充值余额 + 透明分项账单，非隐藏抽水 |
| 支付 | 不按次刷卡（Stripe 2.9%+$0.30）；未来可接 x402 给 Agent |
| MVP | 图生 3D（TripoSR）+ 对话 Tool + 24h 数据删除 |

## License

待定（规划阶段）。实现时主仓倾向 AGPL-3.0，SDK/skills 倾向 Apache-2.0。
