# Skill（Agent 技能包）与提示词资料

一句话理解：**Skill 就是给 AI 的一份“技能说明书”**——一个文件夹加一个 `SKILL.md`，写清楚“什么时候用、怎么做、可以用哪些脚本和模板”，Agent 会在需要时自动加载。

> 背景：Agent Skills 由 Anthropic 于 2025 年提出，2025 年 12 月开源为开放标准，2026 年 10 月捐给 Linux 基金会旗下的 Agentic AI Foundation（AAIF）。ChatGPT、Cursor、GitHub Copilot、VS Code 等 70+ 平台已支持。

## 目录

- [1. 官方规范与文档](#1-官方规范与文档)
- [2. SKILL.md 最小结构](#2-skillmd-最小结构)
- [3. 精选 Skills 仓库](#3-精选-skills-仓库)
- [4. 提示词工程与提示词库](#4-提示词工程与提示词库)
- [5. 写一个好 Skill 的建议](#5-写一个好-skill-的建议)

## 1. 官方规范与文档

- **Agent Skills 开放标准官网** <https://agentskills.io/>
- **Anthropic Agent Skills 文档** <https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview>
- **Anthropic 官方示例 Skills**：含文档处理（docx / pdf / pptx / xlsx）、前端设计等 <https://github.com/anthropics/skills>
- **Claude Code 官方插件目录** <https://github.com/anthropics/claude-plugins-official>
- **skills CLI（Vercel）**：`npx skills` 安装与管理技能 <https://github.com/vercel-labs/skills>
- **Claude Code 文档** <https://code.claude.com/docs>

## 2. SKILL.md 最小结构

```markdown
---
name: my-skill
description: 一句话说明这个 Skill 做什么，以及什么时候该用它。
---

# My Skill

## 使用场景

## 步骤
1. ...
2. ...

## 示例
```

要点：

- `name`：小写字母、数字和连字符，最多 64 个字符
- `description`：最多 1024 个字符，必须同时写清“做什么”和“什么时候用”
- 正文建议控制在 500 行以内，长内容拆到 `references/`
- 可选目录：`scripts/`（脚本）、`references/`（参考文档）、`assets/`（模板与素材）
- 加载机制：启动时只读名称和描述 → 命中任务再读正文 → 需要时再读附属文件

## 3. 精选 Skills 仓库

| 仓库 | 说明 |
| --- | --- |
| [ae-pr-video-editing](../skills/ae-pr-video-editing/SKILL.md) | 本仓库自制：AE / PR 使用技巧与工作流速查 Skill |
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic 官方 Skills 示例库 |
| [obra/superpowers](https://github.com/obra/superpowers) | 社区热门工程实践技能库：TDD、调试、代码审查、Git 工作流 |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Vercel 官方技能集，含 Web 设计规范 |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | 用代码做视频的 Remotion 技能 |
| [trailofbits/skills](https://github.com/trailofbits/skills) | 安全审计与代码安全技能 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 社区技能、资源与工具大全 |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | 另一个高收藏的 Claude Skills 清单 |
| [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) | 视频制作类 Skills 合集：180 个开源仓库按类型整理并做安全分级，中英文 |
| [awesome-skills.com](https://awesome-skills.com/) | 技能与 MCP 在线导航站 |

## 4. 提示词工程与提示词库

- **Prompt Engineering Guide（中文）** <https://www.promptingguide.ai/zh>
- **Anthropic 提示词互动教程** <https://github.com/anthropics/prompt-eng-interactive-tutorial>
- **OpenAI 提示词指南** <https://platform.openai.com/docs/guides/prompt-engineering>
- **LangGPT 结构化提示词** <https://github.com/langgptai/LangGPT>
- **awesome-chatgpt-prompts** <https://github.com/f/awesome-chatgpt-prompts>
- **prompts.chat** <https://prompts.chat/>
- **system-prompts-and-models-of-ai-tools**：各家 AI 工具的系统提示词收集 <https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools>

## 5. 写一个好 Skill 的建议

1. 先想清楚触发条件：`description` 写“做什么 + 什么时候用”，这是 Agent 决定是否加载的依据
2. 步骤要能照做：写清输入、输出和判断标准，少写空话
3. 给例子：正例和反例各来一个最有效
4. 分层放资料：长文档放 `references/`，模板放 `assets/`，脚本放 `scripts/`
5. 写清边界：哪些能做、哪些不要做；涉及不可逆命令时注明要先确认
6. 不写密钥：不要把 API Key、密码写进 Skill 文件
7. 小步测试：换几种说法让 Agent 触发，看它是否按步骤执行
