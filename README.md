# UI 界面视觉改版

对现有UI进行视觉改版，并逐项说明所有主要改动的依据与结果；仅在用户点名时启用。

## 安装

下载仓库 ZIP 并解压，将整个 `ui-visual-redesign` 文件夹放入 `~/.codex/skills/`，保留 `SKILL.md` 和所有附属文件。已有同名 Skill 时先备份和比较，不直接覆盖。

也可以在目标目录尚不存在时使用：

```bash
git clone https://github.com/yutou8827-sys/ui-visual-redesign.git ~/.codex/skills/ui-visual-redesign
```

重新打开 Codex 后按名称调用。其他助手可读取 [SKILL.md](SKILL.md)，安装方式以其自身要求为准。

## 使用示例

```text
使用 $ui-visual-redesign，根据我提供的 UI 截图做视觉改版，保留功能，并说明主要改动依据。
```

这是调用示例，不是已经完成的效果展示。需要素材时请提供自己的输入。

## 文件与使用边界

- [SKILL.md](SKILL.md)：核心工作流程、输出格式和检查规则。
- `references/`、`agents/`（如有）：参考规范与可选界面配置。
- 本仓库提供助手工作流，不包含模型、API 服务、真实简历或其他个人素材。相关能力依赖助手环境及所用模型。
- 模型版本、参考规范及风格限制以文件内容为准，实际使用时应核对对应平台文档。
- 已检查文件结构、内部链接和常见个人信息模式，未进行端到端生成效果验收。
