# Skills 使用说明

本目录存放按 [Agent Skills 开放标准](https://agentskills.io/) 编写的 Skill：一个文件夹 + 一个 `SKILL.md`，可以放进支持 Skills 的 AI 工具里，让助手在对应任务中自动参考。

## 本仓库的 Skills

| Skill | 作用 | 入口 |
| --- | --- | --- |
| ae-pr-video-editing | Adobe Premiere Pro / After Effects 使用技巧顾问：剪辑流程、快捷键、代理、字幕、导出、动效、表达式与排错 | [SKILL.md](ae-pr-video-editing/SKILL.md) |

## 云端保存与跨电脑使用

本仓库就是云端源文件，换电脑时不需要从旧电脑拷贝：打开仓库就能查看，也可以下载后安装到任意 Windows 电脑。

### 方法 A：下载后手动安装（最直观）

1. 在任意电脑打开仓库 <https://github.com/a981684553/ai-video-agent-resources>。
2. 点「Code → Download ZIP」下载并解压。
3. 把 `skills/ae-pr-video-editing` 整个文件夹复制到该电脑的 `C:\Users\<你的用户名>\Doubao\skills\`。
4. 重启豆包客户端或新建会话，即可作为本地 Skill 使用。

### 方法 B：Windows 一键下载安装（PowerShell）

在任意 Windows 电脑打开 PowerShell，执行：

```powershell
$zip = "$env:TEMP\ae-pr-skill.zip"
$dir = "$env:TEMP\ae-pr-skill"
Invoke-WebRequest "https://github.com/a981684553/ai-video-agent-resources/archive/refs/heads/main.zip" -OutFile $zip
Expand-Archive $zip $dir -Force
New-Item -ItemType Directory -Force "$env:USERPROFILE\Doubao\skills" | Out-Null
Copy-Item -Recurse -Force "$dir\ai-video-agent-resources-main\skills\ae-pr-video-editing" "$env:USERPROFILE\Doubao\skills\"
```

执行完重启豆包客户端。以后仓库更新后，重新执行一次这段命令即可覆盖为最新版。

### 方法 C：其他支持 Skills 的工具

- Claude Code 等工具：把 `ae-pr-video-editing` 复制到项目 `.claude/skills/` 或用户目录 `~/.claude/skills/`。
- 支持 skills CLI 的工具：参考 <https://github.com/vercel-labs/skills>。
- 只阅读：在 GitHub 上直接打开 `SKILL.md` 和 `references/` 下的 Markdown 文件。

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
