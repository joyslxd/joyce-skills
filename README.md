# Joyce's AI Skill Hub

Joyce 沉淀与开源的 AI Agent Skill 集合，覆盖办公、电商与广告内容生产等真实工作流。

本仓库由 Joyce 维护。她有上海交通大学背景，目前在大型科技公司担任 AI 产品经理。这里公开的 Skill，来自可复用的日常工作方法，面向需要把 Agent 接入实际内容生产流程的使用者。

当前已发布电商内容 Skill 包 [`pixelflow-skills`](./pixelflow-skills/README.md)（v1.7.0）。办公与广告方向的 Skill 将按同一仓库结构陆续补充。

## 已发布 Skill 目录

`pixelflow-skills` 面向电商图片与视频生产。正式生成媒体、写入资产库或恢复任务时，配套 BORG RISE CLI 版本范围为 `>=4.1.0 <5.0.0`（1.5.0 需 4.1.4 及以上，支持 `models list` 命令）。

| 名称 | 版本 | 用途 | 文档 |
| --- | --- | --- | --- |
| [`pixelflow-skills`](./pixelflow-skills/README.md) | 1.7.0 | 电商图片与视频 Skill 包，包含下列 4 个 Skill，以及宿主接入说明与示例 | [README.md](./pixelflow-skills/README.md) |
| [`borgrise-ecommerce`](./pixelflow-skills/borgrise-ecommerce/SKILL.md) | 1.4.1 | 电商内容总编排：先定调性、核验商品事实并列出待确认宣称，写产品表达卡、站位与空间表和逐拍脚本（分出对话镜头和叙事镜头），再调用下面三个 Skill | [SKILL.md](./pixelflow-skills/borgrise-ecommerce/SKILL.md) |
| [`borgrise-video-analysis`](./pixelflow-skills/borgrise-video-analysis/SKILL.md) | 1.2.1 | 分析参考视频：逐镜头拆出人货交互、场景、拍摄质感和口播节奏，列出复刻时保留和替换的内容 | [SKILL.md](./pixelflow-skills/borgrise-video-analysis/SKILL.md) |
| [`borgrise-video`](./pixelflow-skills/borgrise-video/SKILL.md) | 1.7.0 | 生成视频（正文加 6 个按需读取的参考文件）：选模型、多段连续性（站位空间表、人物与风格锁定、关键帧与交接帧）、叙事镜头四栏写法、按调性控节奏、分段时间码分镜、数字人、出片检查、局部补拍和交付 | [SKILL.md](./pixelflow-skills/borgrise-video/SKILL.md) |
| [`borgrise-image`](./pixelflow-skills/borgrise-image/SKILL.md) | 1.5.1 | 生成和编辑图片：模型选择、真人质感人像、五格人物三视图、视频关键帧，以及包装文字准确的产品静帧与产品三视图 | [SKILL.md](./pixelflow-skills/borgrise-image/SKILL.md) |

Skill 版本登记见 [`pixelflow-skills/registry.json`](./pixelflow-skills/registry.json)。

## 典型工作流

复刻一条带货视频时，由 `borgrise-ecommerce` 做总编排（先定调性、整理站位与空间表及待确认宣称），按下面顺序调用其余三个 Skill：

1. **`borgrise-video-analysis`**：拆解参考视频，整理逐镜头信息，并列出复刻时保留和替换的内容。
2. **`borgrise-image`**：生成主角五格三视图、视频关键帧，以及真人质感人像和包装文字准确的产品参考图。
3. **`borgrise-video`**：结合站位空间表、锁定的人物与风格描述及关键帧/交接帧分段生成视频，完成出片检查、局部补拍和交付。

```text
borgrise-ecommerce
        │
        ├─ 1. borgrise-video-analysis   拆解参考视频
        ├─ 2. borgrise-image            生成人物三视图、关键帧与产品参考图
        └─ 3. borgrise-video            保障多段连续性，分段生成、检查与交付
```

完整规则、更新记录和 CLI 说明见 [`pixelflow-skills/README.md`](./pixelflow-skills/README.md)。

## 快速安装与接入

OpenClaw 可直接从本仓库安装电商总编排 Skill：

```bash
openclaw skills install https://github.com/joyslxd/joyce-skills.git#main:pixelflow-skills/borgrise-ecommerce
```

需要正式生成图片或视频、写入资产库或恢复任务时，安装 BORG RISE CLI（npm 包名 `@borgrise-ai/cli`，版本范围 `>=4.1.0 <5.0.0`，1.5.0 需 4.1.4 及以上）：

```bash
npm install -g @borgrise-ai/cli@latest
borgrise install
```

`borgrise status` 显示已授权时，可继续使用当前授权。

没有 CLI 时，Skill 仍以 `model-native` 模式运行，可完成脚本、分镜和提示词。正式媒体生成、额度扣减、资产入库和任务恢复需要 CLI。

其他宿主的接入示例见 [`pixelflow-skills/examples/`](./pixelflow-skills/examples/)：

- [OpenClaw](./pixelflow-skills/examples/openclaw/README.md)
- [DeepSeek Harness](./pixelflow-skills/examples/deepseek-harness/README.md)

宿主需要提供的操作与安全边界见 [`pixelflow-skills/host-contract.md`](./pixelflow-skills/host-contract.md)。

## 后续规划（Roadmap）

仓库范围覆盖办公、电商与广告。电商方向已通过 `pixelflow-skills` 发布，其余方向按下列占位推进。

### office-skills

办公场景 Skill，即将发布（coming soon）。

### ads-skills

广告内容 Skill，即将发布（coming soon）。

## 相关仓库与交流

- GitHub 主页：[https://github.com/joyslxd](https://github.com/joyslxd)
- PixelFlow 基础设施：[https://github.com/joyslxd/pixelflow](https://github.com/joyslxd/pixelflow)

## 许可证

本仓库使用 [MIT License](./LICENSE)。
