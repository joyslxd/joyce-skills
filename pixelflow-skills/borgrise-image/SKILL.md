---
name: borgrise-image
description: 使用 BORG RISE CLI 生成、编辑和融合图片，包括真人质感人像和包装文字准确的产品静帧；CLI 不可用时提供模型原生降级。
metadata:
  borgrise:
    version: "1.1.0"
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

`borgrise` 后面直接跟的文字会被当成生图描述提交，所以只用文档里列出的子命令，不要试探。不确定参数时先加 `--dry-run`。

## 内容规则

- 用户提供的商品名称、包装、颜色、规格和可见事实优先。
- 不补写包装上的可读文字，不编造功效、评价、价格或品牌资质。
- 需要连续性时复用同一产品、角色和场景描述，不为同一主体随意创建多个参考图。
- 先给出提示词、参数和预估费用，再提交生成，缺少比例、数量或素材时只询问缺失项。

## 模型选择

- 先用 `model list --type 2` 查当前可用的图片模型。尺寸和比例要在该模型支持的范围内：例如 `gpt-image-2` 的参数配置里只有 4K，用默认的 2K 会返回 402。
- 后端返回 402“模型价格配置不存在”时，不会创建任务，也不扣额度。换模型或尺寸即可，这不算重复提交。
- 换新模型前，先用同一段提示词各出一张小样，比较之后再定。

2026-12 的对比结果，供参考：

| 模型 | 真人质感 | 包装文字 | 备注 |
| --- | --- | --- | --- |
| `gpt-image-2` | 好：有毛孔和细小绒毛 | 准确，包括英文小字和容量 | 只有 4K |
| `nanobanana-pro` | 好 | 会写错，例如 “BEFRESHING”“冲金量” | 比 gpt-image-2 便宜 |
| `seeddream-5.0` | 皮肤太光，塑料感重 | — | 真人模特图不要用，带货视频容易卡审 |

## 人像真实感

需要真人质感时，提示词里写看得见的拍摄细节：

- 手机或相机实拍，自然窗光
- 皮肤保留毛孔和细小纹理，不磨皮，不开美颜
- 有碎发，衣服有褶皱，背景有生活物件

不要写“五官精致”“皮肤无瑕”“完美”“CG”“4K 高清”这类词。

同一个主角要在多个镜头里出现时，主角图要拍在场景里、手里拿着产品、脸不被遮挡，不要只出一张白底单人头像。

## 产品静帧和包装文字

用于视频的产品结尾镜头、需要看清包装文字的画面时：

**参考图**：

- 有现成的场景画面时，先把里面的旧产品模糊掉，只保留构图、色调和光线，作为第一张参考图。
- 产品外观和包装文字以用户提供的产品图、三视图为准。

**提示词**：

- 逐行写出包装上的文字和容量，例如“超梦®”“CHAOMENG”“爽肤水”“REFRESHING TONER”“净含量：200 mL”。
- 写明不要画出产品图上的标注文字、卖点图标和其他角度的视图。
- 要给后期文字留位置时，写具体背景，例如“画面上方是虚化的窗户和纱帘”，不要写“留白”。

**出图后核对**：

- 按原分辨率裁切包装区域，逐行和用户的产品图对照。
- 品牌名、品名、英文、卖点行、容量都要对。不对就改提示词重出，不能交付。

## 降级规则

CLI 不可用时可以生成提示词、资产计划或使用宿主原生图片能力，但必须返回：

```json
{"executionMode":"model-native","cliUsed":false,"assetLibrarySynced":false,"taskResumable":false}
```

不能声称结果已进入 BORG RISE 资产库，也不能伪造任务、额度或同步状态。
