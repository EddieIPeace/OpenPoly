# 数据流说明

## 官方云（规划）

```mermaid
sequenceDiagram
    participant U as 用户/Agent
    participant W as Vercel API
    participant Q as Redis 队列
    participant G as RunPod gpu-worker
    participant S as Blob 存储
    participant D as privacy 删除任务

    U->>W: 上传图片 / 对话触发生成
    W->>Q: 创建 job
    W->>G: 异步调用推理
    G->>S: 写入 GLB
    G->>W: webhook 完成
    W->>U: 返回预览/下载链接
    D->>W: 24h 后删除输入与过期文件
```

## 自托管

```mermaid
flowchart LR
    U[用户] --> L[本地 Web + API]
    L --> G[本地或自有 RunPod GPU]
    G --> L
    L --> F[本地磁盘 / MinIO]
```

- LLM：Ollama 本地 Qwen 等
- GPU：本机或用户自己的 RunPod Key
- 无数据经过官方服务器

## 与私有组件边界

| 组件 | 仓库 | 接触用户创作内容？ |
|------|------|-------------------|
| `apps/web` | 公开 | 是（传输层） |
| `packages/privacy` | 公开 | 是（删除策略） |
| `services/gpu-worker` | 公开 | 是（推理） |
| `openpoly-ops` | **私有** | 仅元数据（限额、IP），不用于训练 |

## 实现检查清单

- [ ] 上传路径不写入不可删日志
- [ ] `DATA_RETENTION_HOURS` 驱动定时删除
- [ ] RunPod 调用使用 ephemeral / 无持久卷存用户图
- [ ] 文档与 `packages/privacy` 行为一致
