# ComfyUI 3D 管线参考

> ComfyUI 不是本产品形态范本（节点图太硬核），但是**能力清单**与**开源节点**的重要参考。

## 能否做「建模 → 绑骨 → 动画」全流程？

| 环节 | 能否在 ComfyUI 完成 | 成熟度 |
|------|---------------------|--------|
| 图/文 → 3D | ✅ | 中 |
| 重拓扑 | ⚠️ 部分 | 一般 |
| PBR 贴图 | ✅ | 中 |
| 自动绑骨 | ✅ | 近年进步快 |
| 骨骼动画 | ⚠️ 预览级 | 弱于 DCC |
| 游戏级生产管线 | ❌ | 需 Blender/UE |

**结论**：能拼出整条链路，但是**插件拼装**，不是 Tripo Studio 级一体化产品。

## 典型流水线

```
图片 → 3D 生成节点 → 贴图 → 绑骨节点 → 动画/重定向 → 导出 GLB/FBX
```

## 各环节节点

### 3D 生成

| 方案 | 类型 |
|------|------|
| Hunyuan3D | 开源，显存高 |
| TRELLIS.2 | 开源，质量好 |
| TripoSR | 开源，快轻 |
| Tripo API 节点 | 闭源 API |
| Meshy 6 Partner Node | 闭源 API，ComfyUI 内置模板 |

### 绑骨

| 插件 | 说明 |
|------|------|
| [ComfyUI-UniRig](https://github.com/PozzettiAndrea/ComfyUI-UniRig) | UniRig/MIA，人形推荐 MIA |
| [ComfyUI-SkinToken](https://github.com/Rizzlord/ComfyUI-SkinToken) | 自动骨骼+权重，Mixamo/UE5 命名 |
| Meshy/Tripo Rig Node | 闭源 API |

### 动画

| 插件 | 说明 |
|------|------|
| Meshy Animate Node | 闭源，人形+贴图最佳 |
| Tripo Retarget | 预设动作套用到 rig |
| ComfyUI-mesh2motion | 预览/视频向 |
| Blender Wrapper | 导出到 Blender 精修 |

## 两条路径对比

### A. 全开源本地（贴合本项目）

```
图片 → Hunyuan3D/TripoSR → UniRig/SkinToken → 导出（动画弱）
```

- ✅ 数据可控
- ❌ 显存高、节点复杂

### B. ComfyUI + 商业 API（Comfy Cloud 常见）

```
图片 → Meshy/Tripo Partner Node → 一键 rig+animate → GLB
```

- ✅ 质量接近商业产品
- ❌ 闭源 API，不符合透明定位

## 对本项目 Tool 规划的映射

| ComfyUI 能力 | 本项目 Tool（阶段） |
|--------------|-------------------|
| TripoSR / Hunyuan3D | `generate_3d_from_image`（MVP） |
| 贴图 | `texture_model`（V2） |
| UniRig | `auto_rig`（V3） |
| Retarget | `apply_animation`（V3，预览级） |

社区：[Comfy3D Discord](https://discord.gg/bcdQCUjnHE)

## 开源 3D 模型选型（MVP）

| 模型 | 显存 | 速度 | 协议 |
|------|------|------|------|
| **TripoSR** | 6–8GB | <1s（A100） | MIT，**MVP 首选** |
| InstantMesh | ~16GB | 几十秒 | MIT |
| Hunyuan3D-2 | 16–24GB+ | 分钟级 | 开源 |
| TRELLIS.2 | 16–24GB | 分钟级 | Apache 2.0 |
