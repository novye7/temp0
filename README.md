# Tempo

Tempo 是一个帮编程 Agent 整理临时文件的 Skill。调试脚本、日志、截图和预览都放在项目根目录的 `.scratchpad/`，每项任务一个子目录。继续上次的工作时可以复用同一个目录，清理时也能按任务处理。

## 安装

如果你的 Agent 使用个人 Skill 目录 `~/.agents/skills/`，可以直接克隆本仓库。

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/novye7/tempo.git ~/.agents/skills/tempo
```

## 使用

例如，向 Agent 提出「用 Tempo 整理这次简历排版的预览」。它可以将预览存为 `.scratchpad/2026-12-01-resume-preview/page-1.png`。首次创建目录时，Agent 会在 `.scratchpad/.gitignore` 中写入 `*`，让这些文件留在本地。

完整的目录约定和清理规则见 [SKILL.md](SKILL.md)。

## 许可证

[MIT](LICENSE)
