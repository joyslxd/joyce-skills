# Remote Skill Host Contract

OpenClaw 和 DeepSeek Harness 使用同一份 `SKILL.md`。宿主只需要把以下语义映射到自己的 Tool 或 shell 执行器，不应要求 Skill 直接调用宿主私有 API。

## 最小操作

| 操作 | 输入 | 输出 | 约束 |
| --- | --- | --- | --- |
| `run_command` | 命令、参数、超时 | stdout、stderr、exitCode | 不回显 Token，命令由宿主确认权限 |
| `read_file` | 文件路径 | 文件内容或安全错误 | 只读用户明确提供的文件 |
| `write_file` | 文件路径、内容 | 路径、字节数 | 不写 Skill 包外的凭据或隐藏配置 |
| `ask_user` | 问题、选项 | 用户选择 | 只询问执行所需的缺口 |
| `emit_progress` | 阶段、状态、taskId | 接收确认 | 不把受理状态写成完成 |
| `resume_task` | taskId、等待参数 | 最新状态和结果 | 只能恢复已有任务 |
| `return_artifact` | 结果类型、链接或路径 | 用户可访问的结果 | 标明执行模式和资产库状态 |

## 统一结果字段

Skill 或 CLI 结果应尽量包含：

```json
{
  "executionMode": "borgrise-cli",
  "cliUsed": true,
  "assetLibrarySynced": true,
  "taskResumable": true,
  "taskId": "opaque-task-id",
  "artifacts": []
}
```

模型原生降级必须使用 `executionMode=model-native`，并将无法验证的 BORG RISE 状态设为 `false`。阻断时使用 `executionMode=blocked` 并返回连接 CLI 的下一步。

## OpenClaw

OpenClaw 可以直接从 GitHub 安装 Skill。它可以把 `run_command` 映射到受控 shell Tool，把本地附件通过 `read_file` 交给 Skill。Skill 不要求 OpenClaw 预装 CLI，但需要正式生成、资产同步或任务恢复时应提示用户安装并授权 CLI。

## DeepSeek Harness

DeepSeek Harness 可以把 `run_command` 映射到 shell executor，把 `ask_user` 和 `emit_progress` 映射到 Harness 的交互事件。应保留命令的 JSON 输出，不要从自然语言日志推断 task 成功或资产入库。

## 安全边界

- Skill 文件不包含 Token、Refresh Token、Authorization Header 或 Provider 密钥。
- 宿主负责命令权限、文件范围和敏感输出脱敏。
- Skill 不能把模型判断当作额度、计费、任务终态或资产同步事实。
