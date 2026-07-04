# 路线图

## Phase 1 — MVP（验证需求）

**目标**：证明有人用，摸清单次真实成本。

- [ ] 单图上传 → TripoSR 生成 → Three.js 预览 → 下载 GLB
- [ ] 登录 + 每日免费额度（如 3 次）
- [ ] 任务队列 + 进度条
- [ ] 对话 UI + `generate_3d_from_image` Tool
- [ ] `packages/privacy`：24h 自动删除
- [ ] `skills/image-to-3d/SKILL.md`
- [ ] `services/gpu-worker` + `deploy/runpod/`
- [ ] `docs/PRIVACY.md`、`docs/DATA_FLOW.md`（实现时从本规划细化）
- [ ] `.env.example` + `deploy/docker-compose.yml`

**暂不包含**：绑骨、动画、文生 3D、MCP（可第二周加）

## Phase 2 — 有活跃用户后

- [ ] InstantMesh / Hunyuan3D 提升质量档位
- [ ] 文生 3D（Stable Diffusion + TripoSR 串联）
- [ ] `packages/mcp-server`
- [ ] 模型历史、分享页、embed
- [ ] 预充值余额 + 分项账单

## Phase 3 — 协作与扩展

- [ ] 自动绑骨（UniRig / SkinToken 开源方案）
- [ ] 简单预设动画（重定向，非完整动画编辑器）
- [ ] 企业：SLA、DPA、私有区域
- [ ] Agent 支付：x402 按次 USDC（可选）

## 3D 能力分阶段

| 阶段 | 能力 | 开源方案参考 |
|------|------|-------------|
| MVP | 图 → mesh → GLB | TripoSR |
| V2 | 更高质量 mesh + 贴图 | Hunyuan3D、TRELLIS |
| V3 | 绑骨 | ComfyUI-UniRig、SkinToken |
| V3+ | 预览级动画 | Tripo retarget 思路（自托管开源实现） |

## MVP 最小风控（见 RISK_CONTROL.md）

上线前至少 8 条：登录后生成、每日额度、上传限制、全局 GPU 并发、日成本熔断、IP 限额、高成本二次确认、Turnstile。
