---
name: borgrise-video
description: 编排 BORG RISE 视频脚本、素材和生成任务，CLI 不可用时提供模型原生降级。
metadata:
  borgrise:
    version: "1.0.0"
    domain: video
    layer: orchestration
    mutexGroup: video-facade
    preferredExecutor: borgrise-cli
    fallbackExecutor: model-native
invocation_policy: agent_only
disable-model-invocation: false
user-invocable: true
---

# BORG RISE 视频能力

## 编排顺序

先确认用户目标、主体事实、画幅、时长和素材，再选择一种生成方式：

- 文生视频：`video text`
- 首帧生视频：`video first-frame`
- 首尾帧生视频：`video first-last`
- 参考素材视频：`video reference`
- 本地图片或视频：先使用对应 `upload` 命令

每次提交只创建一个正式任务。CLI 返回 `taskId` 后，只能使用 `task status`、`task wait` 或 `task resume` 查询和恢复。超时、网络中断或 Agent 重启都不能再次提交同一请求。

## 连续性和提示词

- 全片锁定人物、产品、场景、服装、包装和光线，除非用户明确要求变化。
- 视频提示词按“概述、主体场景、时间线、声音、约束”组织。
- 模型、画幅、时长和清晰度通过 CLI 参数传递，不把配置伪装成提示词。
- 不写未经核验的功效、价格、评价或品牌承诺。

## 降级规则

CLI 未安装时，请用户运行 `npm install -g @borgrise-ai/cli@latest`（版本需 >=4.1.0 <5.0.0；不要安装 `@borgrise/cli`，它的版本不满足要求）。`borgrise status` 显示未授权时，再运行 `borgrise install` 完成浏览器授权；已授权时不要重复运行 `install`。

CLI 不可用时可以完成脚本、分镜和提示词。宿主具备原生视频能力时可以继续生成，但必须标注 `executionMode=model-native`，不得声称已扣费、已入库或可用 BORG RISE task 恢复。
