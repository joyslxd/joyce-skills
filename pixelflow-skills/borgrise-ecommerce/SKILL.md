---
name: borgrise-ecommerce
description: 编排电商商品图、短视频脚本、镜头提示词和生成任务，优先使用 BORG RISE CLI。
metadata:
  borgrise:
    version: "1.4.1"
    domain: ecommerce
    layer: orchestration
    mutexGroup: ecommerce-facade
    preferredExecutor: borgrise-cli
    fallbackExecutor: model-native
invocation_policy: agent_only
disable-model-invocation: false
user-invocable: true
---

# BORG RISE 电商内容

仅在用户明确提出电商、引流、爆款、投放或 ROI 目标时使用。先核验商品事实，再生成产品表达卡、分段总览和逐拍脚本。确认后优先使用 `borgrise-image`、`borgrise-video` 和 `borgrise-video-analysis` 对应的 CLI 能力。没有 CLI 时仍可完成脚本、分镜和提示词，但不得声称已生成媒体、扣除额度或写入资产库。

## 工作流

1. 读取用户提供的商品事实和素材，列出事实缺口。
2. 输出产品表达卡，主卖点只选一个。
3. 按“前 3 秒冲突钩子、痛点、产品点名、使用演示、效果对比、价格锚点、促单”组织脚本。
4. 输出成片累计时间轴和每段内部时间轴，段与段首尾相接。
5. 用户确认后，调用图片、视频分析和视频 Skill 规划或生成素材。
6. 长任务只用已有 `taskId` 查询和恢复。

用户要求“复刻”或“参考”某条视频时，先用 `borgrise-video-analysis` 逐镜头拆解原片，再按 `borgrise-video` 的 `references/replica.md`（复刻带货视频）写分镜、口播和提示词。

## 脚本规则

- 全片保持同一套人、货、场，只有痛点镜可以明确标记为用前状态，效果镜必须回到用后状态。
- 每段 15 秒写 4–6 个镜头，30 秒写 8–12 个镜头，台词之间静音不超过 2 秒。长片优先用支持 30 秒一段的模型，选法见 `borgrise-video` 的“选模型”。台词撑不满目标时长时，先告诉用户，不要把每段拉稀。
- 写脚本前先和用户定调性：快切带货还是唯美广告、TVC。唯美广告每 30 秒 6–9 个镜头，每个 3–5 秒，运镜慢而稳，见 `borgrise-video` 的“节奏”。品牌广告按快切带货来写，容易被反馈“没有美感”。
- 多段的长片在脚本阶段就附上全片站位和空间表：每个角色固定在画面哪一侧，每段在哪个空间、怎么和上一段接上。写法见 `borgrise-video` 的 `references/multi-segment.md`。
- 脚本里把镜头分成两类标出来：对话镜头和叙事镜头（穿越、坠落、变化、空间交代）。叙事镜头按 `borgrise-video` 的 `references/narrative-shots.md`写四栏（镜头运动、前景、人物动作、背景变化），不能只写“画面里有什么”。
- 每段只解决一到两个相邻节拍，通常拆成 2–6 段，不能把整条广告塞成一个无结构长镜头。
- 逐拍交付站位和机位、画面、动作、口播原文、动作音、BGM、后期花字占位和引用资产。站位和机位一栏不能留空，写法见 `borgrise-video` 的“镜头调度和节奏”；用户给的脚本这一栏是空的，就由你补上。口播由画面里的人物说出，多段之间用同一段参考音色；BGM 在后期统一加。
- 字幕、价格条和花字只作为后期占位，不写进生成画面中的可读文字。
- 价格、赠品、功效、评价、对比倍数和稀缺性必须来自用户或可信素材，缺失时标记事实缺口。
- 用户给的脚本里的数据和功效宣称（例如“17 大年轻蛋白”“30 年胶原世家”），可以照用户的意思写进口播，但要单独列成“待确认宣称”清单，在写提示词前和交付时各提醒一次。宣称最好在生成前改定：出片后再改，要重新生成整段。

## CLI 和降级

CLI 未安装时，请用户运行 `npm install -g @borgrise-ai/cli@latest`（版本需 >=4.1.0 <5.0.0；不要安装 `@borgrise/cli`，它的版本不满足要求）。`borgrise status` 显示未授权时，再运行 `borgrise install` 完成浏览器授权；已授权时不要重复运行 `install`。

CLI 已连接时使用 `borgrise-image`、`borgrise-video-analysis` 和 `borgrise-video` 的正式执行路径。CLI 未连接时仍可完成产品表达卡、脚本、分镜和提示词，但不得声称图片或视频已生成、已扣费或已写入资产库。正式媒体结果统一标记执行模式。

确认后的生成请求必须避免重复提交。超时只返回已有任务的恢复方式，不创建新任务。
