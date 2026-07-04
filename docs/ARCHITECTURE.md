# 技术架构与部署

## 总体拓扑

```mermaid
flowchart LR
    User[用户 / 第三方 Agent]
    User --> Web[Next.js Web]
    User --> MCP[MCP Endpoint]
    User --> API[OpenAPI]
    Web --> Orch[AI SDK Orchestrator]
    MCP --> Orch
    API --> Orch
    Orch --> Tools[agent-tools]
    Tools --> Queue[(Upstash Redis)]
    Queue --> GPU[RunPod Serverless]
    GPU --> Blob[(R2 / Vercel Blob)]
    Orch --> LLM[开源 LLM API]
    Web --> Neon[(Neon Postgres)]
```

## 分工

| 组件 | 部署位置 | 职责 |
|------|----------|------|
| 前端 + 对话 UI | **Vercel** | Next.js App Router、3D 预览（Three.js） |
| Agent 编排 | **Vercel Functions** | AI SDK `streamText` + tools |
| 长任务等待 | **Vercel Workflow** 或 QStash | GPU 异步任务，避免 Function 超时 |
| 用户 / 任务元数据 | **Neon Postgres** | Vercel Marketplace 接入 |
| 任务队列 | **Upstash Redis** | 免费档够 MVP |
| 3D 文件 | **Vercel Blob** 或 Cloudflare R2 | GLB/OBJ + 签名 URL |
| 3D 推理 | **RunPod Serverless** | 开源 `gpu-worker` 镜像 |
| 对话 LLM | Together / Groq / 自托管 | Qwen、Llama 等 |
| MCP Server | **Vercel**（MVP） | 与 Web 同仓，后期可拆 Worker |

> Vercel **无法跑 GPU**。重算力在 RunPod；编排与信任边界在 Vercel。

## 3D 生成异步流程

```
用户确认生成
  → API 创建 job（Redis + Postgres）
  → 触发 RunPod endpoint
  → RunPod 完成后 webhook 回 Vercel
  → 结果写入 Blob，更新 job 状态
  → 前端 SSE / 轮询 / Workflow 通知用户
```

不要在单个 Route Handler 里阻塞轮询 GPU。

## 为何不用 K8s / Jenkins

| 传统 | 本项目 |
|------|--------|
| Jenkins 流水线 | Git push → Vercel 自动 Preview + Production |
| K8s GPU 集群 | RunPod Serverless scale-to-zero |
| 自建存储 | Blob / R2 |
| 自建 Postgres | Neon Serverless |

CI 最小集：GitHub Actions 仅 lint + test；部署交给 Vercel Git 集成。

GPU 镜像：GitHub Action 在 `services/gpu-worker/**` 变更时 build 推送 Docker，频率低于 Web。

## 建议 Monorepo 结构

参考 Cal.com 模式：

```
openpoly/
├── apps/
│   ├── web/                     # Next.js 主站
│   └── docs/                    # 文档站（可选）
├── packages/
│   ├── core/                    # 核心业务（无密钥）
│   ├── agent-tools/             # Tool / Skill 定义与实现
│   ├── mcp-server/              # MCP Server
│   ├── sdk/                     # TS/Python 客户端
│   ├── privacy/                 # 数据保留、删除、遥测
│   └── ui/                      # 共享 UI
├── services/
│   └── gpu-worker/              # TripoSR 等推理 Docker
├── skills/                      # Cursor / Agent Skill 文件
├── deploy/
│   ├── docker-compose.yml
│   ├── vercel.json
│   └── runpod/
├── docs/                        # 本规划文档
├── .env.example
└── LICENSE
```

## 双仓库

| 仓库 | 可见性 | 内容 |
|------|--------|------|
| `openpoly` | Public | 上表公开部分 |
| `openpoly-ops` | Private | 风控阈值、运营后台、内部 runbook |

## 对话式交互示意

```typescript
// apps/web/app/api/chat/route.ts（概念）
import { streamText } from 'ai';
import { generate3dTool, listModelsTool } from '@openpoly/agent-tools';

export async function POST(req: Request) {
  const { messages } = await req.json();
  return streamText({
    model: openSourceLLM,
    messages,
    tools: {
      generate_3d_from_image: generate3dTool,
      list_my_models: listModelsTool,
    },
  });
}
```

Skill 与 MCP **共用** `packages/agent-tools` 实现，避免两套逻辑。

## Agent 接入方式（按优先级）

1. **MCP** — Cursor、Claude Desktop 等
2. **Skill** — `skills/*/SKILL.md` + 示例
3. **OpenAPI / REST** — 通用集成

## Tool 拆分建议

```
generate_3d_from_image   # 对标 TripoSR
refine_mesh              # 可选，V2
texture_model            # 可选，V2
auto_rig                 # 可选，V3（UniRig 等）
apply_animation          # 可选，V3（预览级）
export_glb
list_models
get_generation_status
```
