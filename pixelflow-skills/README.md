# pixelflow-skills

基于 BORG RISE CLI 的电商图片和视频 Skill 包，当前版本 1.2.0（`borgrise-video` 和 `borgrise-ecommerce` 为 1.2.0，另外两个仍是 1.1.0）。

## 包含的 Skill

| Skill | 负责什么 |
| --- | --- |
| `borgrise-ecommerce` | 电商内容总编排：核验商品事实、写产品表达卡和逐拍脚本，再调用下面三个 Skill |
| `borgrise-video-analysis` | 分析参考视频：逐镜头拆出人货交互、场景、拍摄质感和口播节奏，列出复刻时保留和替换的内容 |
| `borgrise-video` | 生成视频：选模型、站位和机位调度、节奏、分段时间码分镜、人物出镜说话且各段音色统一、出片检查、局部补拍和交付 |
| `borgrise-image` | 生成和编辑图片：模型选择、真人质感人像、包装文字准确的产品静帧 |

复刻某条带货视频的顺序是：`borgrise-video-analysis` 拆解原片 → `borgrise-image` 出主角和产品参考图 → `borgrise-video` 分段生成、检查和补拍。

## 安装

Skill 直接从 GitHub 安装，例如 OpenClaw：

```bash
openclaw skills install https://github.com/joyslxd/joyce-skills.git#main:pixelflow-skills/borgrise-ecommerce
```

其他宿主的接入方式见 `examples/`，宿主需要提供的操作见 `host-contract.md`。

## CLI

需要正式生成图片或视频、写入资产库或恢复任务时，安装 BORG RISE CLI：

```bash
npm install -g @borgrise-ai/cli@latest
```

```bash
borgrise install
```

- 版本要求 `>=4.1.0 <5.0.0`。不要安装 `@borgrise/cli`，它的版本不满足要求。
- `borgrise status` 显示已授权时，不要重复运行 `borgrise install`。
- 没有 CLI 时，Skill 仍可完成脚本、分镜和提示词，结果标记为 `executionMode=model-native`。

## 更新记录

**1.2.0（2026-12）**：根据一条 5 分钟剧情广告的实践更新。

- `borgrise-video`：
  - 新增“镜头调度和节奏”：每段先写站位，每个镜头写机位、景别、运镜和视线；人物默认不看镜头，对话用正反打；参考图只锁长相，不照搬正面构图。15 秒写 4–6 个镜头、30 秒写 8–12 个镜头，台词窗口按字数定，静音不超过 2 秒。
  - 新增“选模型”：`model list` 不列 seedance-2.5，以服务端模型配置为准；`--dry-run` 不验证模型；seedance-2.0、2.5、2.5-flash 的实测时长和每秒扣费；长片优先 30 秒一段。
  - 出片检查：统计切点和静音；逐句核对，模型会整句漏台词或多说；把容易被加的配件写成否定（如“不戴眼镜”）。
  - 局部补拍：两条重做都不完美时，在切镜点拼接。
- `borgrise-ecommerce`：逐拍脚本必须填站位和机位；镜头数和静音规则；台词撑不满时长先告诉用户。

**1.1.0（2026-12）**：根据一次完整的带货视频复刻实践更新。

- `borgrise-video-analysis`：逐镜头拆解表、本地抽帧补全、用语音识别定口播时间、复刻清单。
- `borgrise-video`：
  - 保留人货交互，主角参考图要和产品同框。
  - 分段时间码分镜。
  - 人物出镜说话，从第一段截取参考音色，后面各段沿用。
  - 提交前试运行报价，网络报错时先查任务状态。
  - 包装文字检查，局部补拍和交付。
- `borgrise-image`：模型选择对比、真人质感写法、产品静帧和包装文字核对。
- `borgrise-ecommerce`：复刻类需求指向上面的规则。

**1.0.0**：首个版本。
