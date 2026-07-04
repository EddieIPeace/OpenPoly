# 对标项目与商业参考

## 总览

**没有**一个项目与「开源透明 3D + 对话 Agent + Skill + 按量 GPU」100% 重合且已验证盈利。可组合借鉴：

```
Open3DStudio 产品方向
+ Comfy Cloud 收入方式
+ Dify 的 Agent/MCP
+ Plausible 的透明叙事
+ 私有 ops 风控
```

## 3D 方向

| 项目 | 线上 | 仓库 | 收入 | 借鉴点 |
|------|------|------|------|--------|
| **Open3DStudio** | [open3dstudio.vercel.app](https://open3dstudio.vercel.app) | [FishWoWater/Open3DStudio](https://github.com/FishWoWater/Open3DStudio) | ❌ 未见商业化 | Vercel+自托管 GPU 架构 |
| **3DAIGC-API** | — | [FishWoWater/3DAIGC-API](https://github.com/FishWoWater/3DAIGC-API) | ❌ | 3D API 后端、VRAM 调度 |
| **3DGenStudio** | [3dgenstudio.com](https://3dgenstudio.com) | [visualbruno/3DGenStudio](https://github.com/visualbruno/3DGenStudio) | ❌ | Local-first、ComfyUI |
| **TripoSR** | — | [VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR) | 模型开源/平台闭源 | 行业常见模式 |

## 创意 AI + 收入验证

| 项目 | 线上 | 仓库 | 收入 | 借鉴点 |
|------|------|------|------|--------|
| **ComfyUI / Comfy Cloud** | [comfy.org](https://comfy.org) | ComfyUI 开源 + Comfy Cloud | ✅ 2026 ~$3千万融资、$5亿估值；Netflix/Apple 等 | **开源核心 + 托管 GPU 积分** |
| **fal.ai** | [fal.ai](https://fal.ai) | 平台闭源 | ✅ 估 ~$4亿 ARR | 按量 GPU 经济学；非开源平台范本 |

## Agent / 对话

| 项目 | 线上 | 仓库 | 收入 | 借鉴点 |
|------|------|------|------|--------|
| **Dify** | [dify.ai](https://dify.ai) | [langgenius/dify](https://github.com/langgenius/dify) | ✅ 融资 + 企业客户 | MCP、工作流、限制转售 |
| **Langfuse** | [langfuse.com](https://langfuse.com) | [langfuse/langfuse](https://github.com/langfuse/langfuse) | ✅ Cloud + Enterprise | MIT、MCP、托管省心 |
| **Open WebUI** | [openwebui.com](https://openwebui.com) | [open-webui/open-webui](https://github.com/open-webui/open-webui) | 企业许可 + Sponsor | 隐私叙事、自托管 |

## 透明商业范本

| 项目 | 线上 | 仓库 | 收入 | 借鉴点 |
|------|------|------|------|--------|
| **Plausible** | [plausible.io](https://plausible.io) | [plausible/analytics](https://github.com/plausible/analytics) | ✅ 2022 $1M+ ARR，4 人自举 | **云 ≈ 开源同代码**、透明叙事 |
| **Cal.com** | [cal.com](https://cal.com) | [calcom/cal.com](https://github.com/calcom/cal.com) | ✅ 云 + 企业 | Next.js monorepo、`/ee` |
| **PostHog** | [posthog.com](https://posthog.com) | [PostHog/posthog](https://github.com/PostHog/posthog) | ✅ 大规模融资 | 公开 handbook、Open Core |

## 开源网站源码对照（可直接 clone 看）

1. **Plausible** — 最贴近「商业站 = 开源仓库」
2. **Cal.com** — `apps/web` 即主站，对照 `/ee` 看未开源部分
3. **PostHog** — 大型 SaaS 开源范例

## 收入结构行业经验

- 自托管用户：人数多，**<1% 收入**
- 云托管：20–30% 用户，**60–70% 收入**
- 企业：<5% 用户，**30–40% 收入**

## 组合公式（本项目）

| 学谁 | 学什么 |
|------|--------|
| Comfy Cloud | 积分/按量托管，不卖闭源模型 |
| Dify | MCP + Skill 与 Web 共用 Tool |
| Plausible | 透明文档 + 云托管收费 |
| Open3DStudio | 3D 产品与部署拆分 |
| 不学 fal/Meshy 闭源 API | 作经济学参考，不作价值观范本 |
