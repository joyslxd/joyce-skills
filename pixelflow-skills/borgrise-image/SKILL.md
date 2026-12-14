---
name: borgrise-image
description: 使用 BORG RISE CLI 生成、编辑和融合图片，CLI 不可用时提供模型原生降级。
metadata:
  borgrise:
    version: "1.0.0"
    domain: image
    layer: method
    preferredExecutor: borgrise-cli
    fallbackExecutor: model-native
invocation_policy: agent_only
disable-model-invocation: false
user-invocable: true
---

# BORG RISE 图片能力

## 执行规则

先检查 `borgrise --version` 和 `borgrise status`。CLI 未安装时，请用户运行 `npm install -g @borgrise-ai/cli@latest`（版本需 >=4.1.0 <5.0.0；不要安装 `@borgrise/cli`，它的版本不满足要求）。`borgrise status` 显示未授权时，再运行 `borgrise install` 完成浏览器授权；已授权时不要重复运行 `install`。

CLI 已连接时优先使用：

- 文生图或参考图：`image generate`
- 局部修改：`image edit`
- 多图融合：`image fusion`
- 本地素材：先用 `upload image`
- 长任务：使用返回的 `taskId` 执行 `task wait` 或 `task resume`

同一个用户请求只提交一次正式任务。超时只表示本地等待结束，不得重新提交；必须保留 `taskId` 并提供恢复命令。

## 内容规则

- 用户提供的商品名称、包装、颜色、规格和可见事实优先。
- 不补写包装上的可读文字，不编造功效、评价、价格或品牌资质。
- 需要连续性时复用同一产品、角色和场景描述，不为同一主体随意创建多个参考图。
- 先给出提示词和参数，再提交生成，缺少比例、数量或素材时只询问缺失项。

## 降级规则

CLI 不可用时可以生成提示词、资产计划或使用宿主原生图片能力，但必须返回：

```json
{"executionMode":"model-native","cliUsed":false,"assetLibrarySynced":false,"taskResumable":false}
```

不能声称结果已进入 BORG RISE 资产库，也不能伪造任务、额度或同步状态。
