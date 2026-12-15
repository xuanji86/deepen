# deepen · Codex

在原有范围内深化提示词。先核实可查的信息，只对影响结果的缺口逐个提问，再给出可复制的提示词和验收标准，等你确认后执行。

## 安装

在未安装同名技能的环境中运行以下命令。如果已经安装，请先比对现有文件，避免重复安装。

```bash
git clone --branch codex --single-branch https://github.com/xuanji86/deepen.git "$HOME/.agents/skills/deepen"
```

## 使用

在 Codex 输入框中选择 `$deepen`，接着写下你的需求。

```text
$deepen 帮我检查这个项目的缓存失效逻辑
```

技能只在明确调用时加载。支持选择框时会优先用它提供选项，其他情况下使用文字提问。

Claude Code 版本见 [main 分支](https://github.com/xuanji86/deepen/tree/main)。
