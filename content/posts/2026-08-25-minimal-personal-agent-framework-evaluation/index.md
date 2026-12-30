---
title: "轻量个人助理 Agent 选型：Hermes、OpenClaw、nanobot 与开发框架怎么选"
date: 2026-08-25T11:35:00+08:00
publishDate: 2026-08-25T11:35:00+08:00
description: "在 Lark 私聊、低资源 VPS、MCP、任务恢复与最小权限条件下比较三类成品助理与开发框架；区分文档能力、历史实测、候选测试。"
tags: ["AI Agent", "Hermes Agent", "OpenClaw", "nanobot", "PydanticAI", "MCP"]
categories: ["个人助理智能体", "技术选型"]
draft: false
lastmod: 2026-12-30
---

> 2026 年 8 月的选型记录，2026-12-30 按官方文档更新。当前没有同环境、同版本、同任务的 RSS、恢复和成功率对照，因此不做性能或安全性排名。

## 先把问题拆成两个层次

目标是一台低资源 VPS 上服务单个用户的个人助理：Lark 私聊，少量记忆，定时任务，MCP 工具和受控运维。采用远程模型。我的历史实践显示维护完整应用外壳的成本随能力扩张上升，因此优先复用现有成品；真正的操作权限由独立服务判定。

```text
成品助理：渠道 + 会话/调度 + 通用工具
开发框架：模型接口 + 运行时/编排，需要自己做应用外壳
专业工具：服务端身份、范围、审批、独立验收
```

## 选型矩阵（文档级别，不等于已验证）

| 方案 | 主要证据 | 对本场景的取舍 |
|---|---|---|
| Hermes Agent | [现有 Feishu 文档](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/messaging/feishu.md)、[官方插件](https://github.com/NousResearch/hermes-official-plugins) | Feishu/Lark 已迁出核心，由官方 Feishu 插件提供；需按 Agent 配置验证权限和恢复 |
| OpenClaw | [Feishu 插件](https://docs.openclaw.ai/channels/feishu)、[安装要求](https://docs.openclaw.ai/install) | 通道及插件能力丰富，但运行方式、工具开放范围及升级需独立复核 |
| nanobot | [Feishu 接入](https://github.com/HKUDS/nanobot/blob/main/docs/guides/feishu-ai-agent.md) | 可作为较简洁的 Python 助理候选；实际内存和稳定性未横测 |
| OpenAI Agents SDK | [审批与恢复](https://openai.github.io/openai-agents-python/human_in_the_loop/)、[MCP](https://openai.github.io/openai-agents-python/mcp/) | 自定义核心；渠道、任务调度、消息去重及运维自己做 |
| PydanticAI | [持久执行](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/) | 类型及外部工作流适配有价值，额外持久化平台可能增加运维 |
| Agno / LangGraph / Letta | [Agno](https://docs.agno.com/agent-os/introduction)、[LangGraph](https://langchain-ai.github.io/langgraph/reference/)、[Letta](https://github.com/letta-ai/letta) | 分别作为平台、编排与长期状态后端的候选；不能直接与成品助理做空闲资源或完备度排名 |

原有 Hermes Gateway 的使用经历不能替代当前部署的复验。OpenClaw 的 Node 要求随发布变化，当前安装文档列出的推荐分支包括 Node 26；不把旧版本要求当作永久兼容性。nanobot 的历史安全讨论是风险线索，不代表最新版本存在某个未修复问题。采用任何一个都固定具体 release/commit、运行时版本、插件及配置并核对安全公告。

## 先复用 Hermes，其他作为留选

针对已有使用经验，我倾向先验证当前 Hermes 配置：仅开 Lark 插件、基础会话、必要的定时和白名单 MCP；禁用不需要的宿主机工具，实际核对通道隔离、发送人、重连与高风险审批。普通任务正常不代表重启后记忆和事务状态不丢失，需使用合成数据单独验证。若有明确的缺失能力，再考虑 OpenClaw 或 nanobot。框架 SDK 只有在需要定制运行时、严格审计和替代成品外壳时才进入对照。

## 测试契约：同一个任务才可比较

1. 固定模型、API 上限、主机规格、具体版本和任务输入，除必要适配外不改变任务语义。
2. Lark 使用隔离测试账号，验证私聊回执、断线重连、消息去重、工具失败与重启恢复。
3. MCP 测正常工具、未知工具、拒绝授权、重复提交、超时未知状态；禁止真实生产副作用。
4. 测空闲/峰值（含子进程）、P95、重试、人工复核分钟、最终验收通过数、安全事件。
5. 统计模型、执行、重试和复核成本；拒绝正确率与可交付任务成功率分开，零通过时单位合格任务成本不可计算。

先完成小样，再决定是否跑 72 小时稳定性。参考 [轻量 Agent 实用基准](/posts/2026-08-25-minimal-agent-practical-benchmark/) 和 [Luck Ops MCP 设计](/posts/2026-08-25-luck-ops-mcp-design/)。这些是后续验收步骤，不是本次新做的实测或生产上线记录。
