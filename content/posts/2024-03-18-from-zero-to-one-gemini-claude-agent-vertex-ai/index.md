---
title: "从零到一：Gemini 与 Claude 智能体架构实践（Vertex AI 历史笔记）"
date: 2024-03-18T00:31:16+08:00
draft: false
tags: ["Agent", "Gemini", "Claude", "Vertex AI"]
categories: ["个人助理智能体"]
description: "一篇 2026 年重写的 Agent 架构实战笔记：从模型选择、Vertex AI 部署、工具层、记忆层到上线清单，梳理一个可运行 AI Agent 的基本工程结构。"
lastmod: 2026-12-30
aliases: ["/posts/from-zero-to-one-gemini-claude-agent-vertex-ai"]
---
> 本文源于 2024 年笔记，2026 年重写。以下为架构与 SDK 调用方式，不是当前模型清单、免费额度承诺，也未在本次勘误中运行付费模型 API。

构建一个真正能用的 AI Agent，不是调 API 写段对话就完事。你需要的是：能接工具、能记忆、能扩展、能上线的完整系统。

## 技术选型

### 模型选择

| 方案 | 选择依据 | 适用场景 |
| --- | --- | --- |
| Gemini | 固定型号与区域，测文本、多模态和工具调用 | 长文档、工具链 |
| Claude | 固定供应商与版本，测代码及复杂任务 | 代码、复杂推理 |
| 双模型 | 需要实际质量差异与成本依据 | 回退或独立校验 |

以 [Google 模型清单](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/models) 和 [Google Gen AI SDK](https://googleapis.github.io/python-genai/) 的当前定义为准。模型可用性、退役日期、区域、配额和费用都必须在实际项目中验证。

### 部署平台

**Vertex AI**（推荐 GCP 用户）：
- 统一接口管理多个模型
- 根据网络、身份、区域与数据策略配置访问；使用托管 API 不自动意味着流量仅在私有网络内
- ADC 认证，无需手动管理 key

**Gemini Developer API**（快速原型）：
- 免费额度及费用随模型、账户和地区变化，调用前核对官方价格
- API Key 简单直接
- 适合单机开发阶段

## 核心架构

```
用户输入
    ↓
主控制器（LLM 决策）
    ├── 工具调用 → Shell / File / Web / API
    ├── 记忆读写 → 持久化存储
    └── 子代理 → 并行任务
    ↓
输出生成
```

### 1. 工具层

基础工具集：
- `run_shell`：在明确权限和隔离范围内执行经验证的命令
- `read_file` / `write_file`：文件操作
- `web_search` / `web_extract`：网络搜索
- `memory`：记忆读写

扩展工具：
- 优先组合现有工具；确有缺口时按 [动态能力审核](/posts/2026-09-28-agent-skill-anatomy-03-self-improving/) 的思路审查候选

### 2. 记忆层

三层记忆：
- **身份记忆**：用户偏好、项目上下文（每轮注入）
- **经验记忆**：踩坑记录、最佳实践（按需检索）
- **会话状态**：当前任务进度（对话历史）

### 3. 安全层

- 权限最小化：不用 root 运行
- 命令白名单：高危命令需确认
- 输出截断：防止工具输出打爆上下文

## 实战代码：Vertex AI 调用

```python
import os
from google import genai
from google.genai import types

# 与已安装 SDK 版本匹配；项目和区域已启用模型服务。
client = genai.Client(enterprise=True, project=os.environ["GOOGLE_CLOUD_PROJECT"],
                      location=os.environ["GOOGLE_CLOUD_LOCATION"])

response = client.models.generate_content(
    model=os.environ["GEMINI_MODEL"],
    contents="分析这段代码的性能问题并给出优化建议",
    config=types.GenerateContentConfig(
        temperature=0.3,
        max_output_tokens=4096,
    ),
)
print(response.text)
```

## 踩坑记录

### 1. 上下文溢出

问题：对话过长，超过模型 context_length。
解决：先记录实际模型上下文、Token 预算与保留约束；压缩阈值应由测试决定，不能把历史参数当通用值。

### 2. 工具输出过大

问题：`run_shell` 执行 `cat` 大文件，返回打爆上下文。
解决：限制工具输出 max_bytes=20000，超出截断。

### 3. 多轮 tool call 的 thought_signature

问题：Gemini 3.x 多轮 tool call 报 400。
解决：用 Interactions API 自动管理，或在 Proxy 层缓存回放。

### 4. 模型 fallback 配置

问题：主模型 429 后 fallback 到 8K 上下文模型，长对话直接 413。
解决：切换前检查实际请求长度、工具协议、数据策略与候补模型上下文和输出预算；容量不足时明确降级，不强行发请求。

## 上线清单

- [ ] systemd 服务配置（自动重启）
- [ ] 环境变量隔离（key 不硬编码）
- [ ] 日志轮转（journalctl）
- [ ] 监控告警（内存、token 消耗）
- [ ] 备份策略（Git 仓库 + 记忆文件）

> Agent 不是 demo，是工程系统。从能跑到能稳，中间隔的是运维思维。

