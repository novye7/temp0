# ![temp0](assets/cover.jpg)

temp0 给编程 Agent 一个放临时文件的地方。调试脚本、日志和截图都放进项目根目录的 `.scratchpad/`，每项任务一个目录。下次接着做，还能找到上次的现场。

## 安装

如果你的 Agent 从 `~/.agents/skills/` 加载 Skill，运行：

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/novye7/temp0.git ~/.agents/skills/temp0
```

如果使用其他 Skill 目录，把克隆命令的目标路径换成对应目录下的 `temp0/` 即可。

## 使用

> 用 temp0 排查导出时少了一页的问题，把复现脚本、日志和预览图放在一起。

Agent 会为这次排查建一个目录。例如：

```text
.scratchpad/
├── .gitignore
└── 2026-12-01-export-check/
    ├── reproduce.py
    ├── run.log
    └── page-preview.png
```

第一次创建 `.scratchpad/` 时，Agent 会在里面的 `.gitignore` 写一行 `*`。这样，Git 会忽略这些临时文件，仓库根目录的忽略规则也无需修改。

之后说「接着查上次少页的问题」，Agent 会继续用同一目录。文件默认保留。说「清理这次导出排查的临时文件」时，Agent 会先列出要删除的目录，等你确认。

[完整 Skill 约定](SKILL.md) · [MIT 许可证](LICENSE)
