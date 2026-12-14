# OpenClaw 安装示例

OpenClaw 可以直接从远程 Git 仓库安装 `borgrise-ecommerce`，不要求先安装 CLI：

```bash
openclaw skills install https://github.com/joyslxd/joyce-skills.git#main:pixelflow-skills/borgrise-ecommerce
```

安装后，Skill 会检查 `borgrise --version` 和 `borgrise status`。没有 CLI 时可以继续完成脚本、分镜和提示词。需要正式图片、视频、资产库或任务恢复时，用户再安装：

```bash
npm install -g @borgrise-ai/cli@latest
borgrise install
```

OpenClaw 应将 CLI 调用、用户确认、进度事件和任务恢复映射到 `host-contract.md` 中的统一操作。
