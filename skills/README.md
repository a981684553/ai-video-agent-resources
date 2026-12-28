# Skills 使用说明

本目录存放按 [Agent Skills 开放标准](https://agentskills.io/) 编写的 Skill：一个文件夹 + 一个 `SKILL.md`，可以放进支持 Skills 的 AI 工具里，让助手在对应任务中自动参考。

## 本仓库的 Skills

| Skill | 作用 | 入口 |
| --- | --- | --- |
| ae-pr-video-editing | Adobe Premiere Pro / After Effects 使用技巧顾问：剪辑流程、快捷键、代理、字幕、导出、动效、表达式与排错 | [SKILL.md](ae-pr-video-editing/SKILL.md) |

## 如何使用

1. **配合 Claude Code / 其他支持 Skills 的工具**：把 `skills/ae-pr-video-editing/` 整个文件夹复制到该工具的 skills 目录（例如项目内的 `.claude/skills/` 或个人目录 `~/.claude/skills/`），重启后即可被自动加载。
2. **配合支持 skills CLI 的工具**：参考 <https://github.com/vercel-labs/skills> 的用法，从本仓库安装 `ae-pr-video-editing`。
3. **手动使用**：把 `SKILL.md` 和 `references/` 的内容发给 AI 助手，或贴进对话当作提示词。

## 目录结构

```
skills/
└── ae-pr-video-editing/
    ├── SKILL.md                    # 何时使用 + 工作方式 + 自检清单
    └── references/
        ├── recipes.md              # 10 个实操配方：活动视频、字幕、闪避、抠像、片头等
        ├── expressions.md          # AE 表达式速查与报错排查
        ├── premiere-pro.md         # PR 工作流、快捷键、实用技巧
        ├── after-effects.md        # AE 工作流、快捷键、表达式
        └── workflow-export.md      # AE + PR 联动、导出参数、排错
```

编写自己的 Skill 可参考 [docs/skill.md](../docs/skill.md)。
