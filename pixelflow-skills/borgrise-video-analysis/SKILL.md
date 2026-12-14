---
name: borgrise-video-analysis
description: 分析视频并输出结构化内容、镜头和声音信息，CLI 不可用时允许模型原生分析。
metadata:
  borgrise:
    version: "1.0.0"
    domain: video-analysis
    layer: method
    preferredExecutor: borgrise-cli
    fallbackExecutor: model-native
invocation_policy: agent_only
disable-model-invocation: false
user-invocable: true
---

# BORG RISE 视频分析

## 执行规则

优先使用 `video analyze` 或 `video decompose`。本地视频先用 `upload video`，远程视频保留用户提供的 URL。提交后记录返回的 `taskId`，超时使用 `task status` 或 `task resume`，不重复创建分析任务。

## 分析输出

按用户目标输出结构化结果，可包含：

- 视频概述和主题
- 镜头顺序、时间范围和转场
- 人物、产品、场景和动作
- 口播、环境音和音乐
- 画幅、节奏、视觉风格和可复用提示词

区分视频中可直接观察的事实和模型推断。不能把推断写成商品功效、价格、评价或品牌事实。

## 降级规则

CLI 未安装时，请用户运行 `npm install -g @borgrise-ai/cli@latest`（版本需 >=4.1.0 <5.0.0；不要安装 `@borgrise/cli`，它的版本不满足要求）。`borgrise status` 显示未授权时，再运行 `borgrise install` 完成浏览器授权；已授权时不要重复运行 `install`。

模型原生分析时说明分析来源、输入范围和局限，并返回：

```json
{"executionMode":"model-native","cliUsed":false,"assetLibrarySynced":false,"taskResumable":false}
```
