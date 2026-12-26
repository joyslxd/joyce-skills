# pixelflow-skills

基于 BORG RISE CLI 的电商图片和视频 Skill 包，当前版本 1.4.0（`borgrise-video` 1.4.0，`borgrise-image` 1.3.0，另外两个 1.2.0）。需要 BORG RISE CLI 4.1.4 及以上（`models list` 命令）。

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

**1.4.0（2026-12）**：同步 CLI 4.1.4 的新模型和数字人命令。

- `borgrise-video`（1.4.0）：
  - 新增“数字人”：`digital-human avatar create/list/refs` 注册和查询虚拟人像资产，视频里用 `asset://` 引用；`digital-human generate` 生成单人对口型口播视频；history/delete 管理记录。
  - 选模型：列出 seedance-2.0/2.0-fast/2.0-mini/2.5/2.5-flash/2.6 的清晰度、时长和生成方式；2.6 新上线未实测；“编辑视频”“延伸视频”暂无 CLI 子命令。
- `borgrise-image`（1.3.0）：列出当前图片模型（image-2.5/2.6 flare/sunburst、seedream-5.5、Nanobanana-3）和尺寸；旧对比表标为已下线的参照；真人人像要注册成虚拟人像资产再进视频。

**1.3.0（2026-12）**：根据一条 4 分钟央广外星人广告的复刻实践更新，并适配 CLI 4.1.4。

- `borgrise-video`（1.3.0）：
  - 选模型改用 `models list --type video`（4.1.4 起直接列出 seedance-2.5、2.5-flash、2.6）。
  - 新增“复刻运镜”：每段传入原片对应片段作参考视频，裁画幅、遮字幕、静音、加速到 15 秒内。
  - 新增“情绪和变化程度要写具体”：不用“满是皱纹”“惊恐尖叫”这类极端词，写成可量化的程度。
  - 新增“画面里的文字道具”：屏幕、海报上的乱码要在提示词里点名，出了就后期模糊。
  - 节奏：最后一句台词后留 1.5 秒，避免段尾截断。
  - 声音：多人对话按编号传参考音频；第一段确认后可并行提交其余各段。
  - 局部补拍：最短 4 秒取中间一段，画面声音一起换，PSNR 核对未改部分。
  - 交付：SRT 按口播稿校正同音错字；列出未确认的肖像授权和功效宣称。
- `borgrise-image`（1.2.0）：模型列表改用 `models list --type image`，提醒 `gpt-image-2` 已下线；多张实拍图不一致时先确认再出三视图；强色光场景里的角色染色问题。
- `borgrise-video-analysis`（1.2.0）：新增“参考视频切片表”。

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
