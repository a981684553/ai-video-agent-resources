# Agent（智能体）资料

从“看懂概念”到“亲手搭一个”，按学习顺序整理教程、工具和框架。

## 目录

- [1. 入门概念](#1-入门概念)
- [2. 系统学习教程](#2-系统学习教程中文优先)
- [3. 编程 Agent 与 AI IDE](#3-编程-agent-与-ai-ide)
- [4. 低代码 / 零代码 Agent 平台](#4-低代码--零代码-agent-平台)
- [5. 开发框架](#5-开发框架)
- [6. 协议与工具生态](#6-协议与工具生态)
- [7. 精选清单](#7-精选清单)
- [8. 怎么选（按需求）](#8-怎么选按需求)

## 1. 入门概念

- **Anthropic《Building effective agents》**：讲清 Agent、工作流和常见设计模式 <https://www.anthropic.com/engineering/building-effective-agents>
- **Lilian Weng《LLM Powered Autonomous Agents》**：经典长文，规划、记忆、工具三件套 <https://lilianweng.github.io/posts/2023-06-23-agent/>
- **微软《AI Agents for Beginners》**：面向初学者的系列课程 <https://github.com/microsoft/ai-agents-for-beginners>
- **Hugging Face Agents Course**：免费 Agent 课程，含实战项目 <https://huggingface.co/learn/agents-course>

## 2. 系统学习教程（中文优先）

| 教程 | 简介 | 链接 |
| --- | --- | --- |
| Hello-Agents《从零开始构建智能体》 | Datawhale 系统性 Agent 教程：原理、范式、记忆、RAG、多智能体与实战 | <https://github.com/datawhalechina/hello-agents> ｜ [在线阅读](https://hello-agents.datawhale.cc/) |
| how-agentic《从零开始设计智能体》 | Hello-Agents 续作（2026-12 开源）：10 章 + 6 大专题项目，配完整代码 | <https://github.com/datawhalechina/how-agentic> ｜ [在线阅读](https://datawhalechina.github.io/how-agentic/zh/) |
| Agent-Learning-Hub | Datawhale 整理的 Agent 学习路线与资料索引 | <https://github.com/datawhalechina/Agent-Learning-Hub> |
| llm-cookbook | 吴恩达大模型课程中文笔记 | <https://github.com/datawhalechina/llm-cookbook> |

## 3. 编程 Agent 与 AI IDE

| 工具 | 说明 | 链接 |
| --- | --- | --- |
| Claude Code | Anthropic 终端编程 Agent，支持 Skills、插件与 MCP | <https://code.claude.com/> ｜ <https://github.com/anthropics/claude-code> |
| OpenAI Codex | OpenAI 编程 Agent（桌面端 / CLI / IDE 插件） | <https://github.com/openai/codex> |
| Cursor | AI 代码编辑器 | <https://cursor.com/> |
| GitHub Copilot | GitHub 官方 AI 编程助手 | <https://github.com/features/copilot> |
| TRAE | 字节跳动 AI IDE | <https://www.trae.cn/> |
| Windsurf | Agent 式代码编辑器 | <https://windsurf.com/> |
| Cline | 开源 VS Code Agent 插件 | <https://github.com/cline/cline> |
| Aider | 终端里的 AI 结对编程 | <https://github.com/Aider-AI/aider> |
| OpenHands | 开源软件工程 Agent | <https://github.com/All-Hands-AI/OpenHands> |
| Continue | 开源 IDE 编程助手 | <https://github.com/continuedev/continue> |

## 4. 低代码 / 零代码 Agent 平台

| 平台 | 说明 | 链接 |
| --- | --- | --- |
| 扣子 Coze | 字节跳动：Bot、工作流、插件、知识库一站式搭建 | <https://www.coze.cn/> |
| Dify | 开源 LLM 应用平台，可视化编排 Agent 与工作流 | <https://dify.ai/> ｜ <https://github.com/langgenius/dify> |
| n8n | 开源自动化工作流，可接 AI 节点 | <https://n8n.io/> ｜ <https://github.com/n8n-io/n8n> |
| FastGPT | 开源知识库问答 / RAG 平台 | <https://github.com/labring/FastGPT> |
| RAGFlow | 开源 RAG 引擎 | <https://github.com/infiniflow/ragflow> |
| Flowise | 拖拽式 LLM 应用搭建 | <https://github.com/FlowiseAI/Flowise> |
| Langflow | 可视化构建 Agent | <https://github.com/langflow-ai/langflow> |
| Manus | 通用型 AI Agent 产品 | <https://manus.im/> |

## 5. 开发框架

| 框架 | 说明 | 链接 |
| --- | --- | --- |
| OpenAI Agents SDK | OpenAI 官方 Agent 开发框架 | <https://github.com/openai/openai-agents-python> |
| LangChain / LangGraph | 大模型应用与图式多 Agent 编排 | <https://github.com/langchain-ai/langchain> ｜ <https://github.com/langchain-ai/langgraph> |
| LlamaIndex | 数据接入与 RAG 框架 | <https://github.com/run-llama/llama_index> |
| CrewAI | 多智能体协作框架 | <https://github.com/crewAIInc/crewAI> |
| Microsoft Agent Framework | AutoGen 与 Semantic Kernel 的官方后继者 | <https://github.com/microsoft/agent-framework> ｜ [中文文档](https://learn.microsoft.com/zh-cn/agent-framework/overview/) |
| Google ADK | Google Agent Development Kit（Python） | <https://github.com/google/adk-python> |
| MetaGPT | 多智能体“AI 软件公司” | <https://github.com/FoundationAgents/MetaGPT> |
| AutoGPT | 经典自主 Agent 项目 | <https://github.com/Significant-Gravitas/AutoGPT> |
| AutoGen | 已归档停止维护，新项目请改用 Microsoft Agent Framework | <https://github.com/microsoft/autogen> |

## 6. 协议与工具生态

- **MCP（Model Context Protocol）**：让模型统一连接外部工具与数据 <https://modelcontextprotocol.io/>
- **MCP 官方参考服务器**：<https://github.com/modelcontextprotocol/servers>
- **MCP Registry**：官方 MCP 服务器目录 <https://registry.modelcontextprotocol.io/>
- **awesome-mcp-servers**：社区 MCP 服务器大全 <https://github.com/punkpeye/awesome-mcp-servers>
- **A2A（Agent2Agent 协议）**：让不同 Agent 互相协作 <https://github.com/a2aproject/A2A>
- **Agent Skills**：让 Agent 按需加载技能 <https://agentskills.io/>，详见 [Skill 分册](skill.md)

## 7. 精选清单

- **awesome-ai-agents** <https://github.com/e2b-dev/awesome-ai-agents>
- **awesome-llm-apps**：可运行的 LLM 应用合集 <https://github.com/Shubhamsaboo/awesome-llm-apps>
- **AI Agents for Beginners** <https://github.com/microsoft/ai-agents-for-beginners>
- **Agent-Learning-Hub** <https://github.com/datawhalechina/Agent-Learning-Hub>

## 8. 怎么选（按需求）

- 想 10 分钟做一个能用的问答 Bot → 扣子 Coze
- 想用自己电脑 / 私有数据部署知识库 → Dify 或 FastGPT
- 想自动串联各种软件 → n8n
- 想写代码深度定制 → OpenAI Agents SDK / LangGraph / Microsoft Agent Framework
- 想给 Agent 加技能和工具 → 学 MCP 与 Agent Skills（见 [Skill 分册](skill.md)）
