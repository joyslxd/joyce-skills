# DeepSeek Harness 安装示例

DeepSeek Harness 可以把远程 Skill 目录放入自己的 Skill 搜索路径：

```bash
git clone https://github.com/joyslxd/joyce-skills.git
```

将 `joyce-skills/pixelflow-skills/borgrise-ecommerce` 目录加入 Harness 的 Skill 路径即可。CLI 是推荐执行器，但不是 Skill 加载的前置条件：

```bash
npm install -g @borgrise-ai/cli@latest
borgrise install
borgrise status
```

Harness 应保留 `borgrise` CLI 的 JSON 输出，并通过 `run_command`、`resume_task` 和 `return_artifact` 传递结果。CLI 不可用时，Skill 按 manifest 进入模型原生降级路径。
