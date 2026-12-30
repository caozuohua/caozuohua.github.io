---
title: "google-genai SDK 实战：双后端认证、工具协议与成本验证"
date: 2026-06-25
publishDate: 2026-06-25
description: "复盘 Gemini SDK 接入、thought signature、流式工具调用和代理兼容问题；按 2026-12-30 官方文档校正版本与计费，示例不默认调用付费 API。"
tags: ["google", "genai", "gemini", "vertex-ai", "python", "sdk", "proxy", "streaming"]
categories: ["技术"]
draft: false
aliases: ["/posts/google-genai-sdk-complete-guide/"]
lastmod: 2026-12-30
---

> 2026 年 6 月的 Hermes-lite 接入笔记，2026-12-30 勘误。早期版本的调用方式与当前 SDK 不完全一致；本次核对文档与代码结构，没有运行真实模型请求。

## 一、先固定版本和后端

[PyPI](https://pypi.org/project/google-genai/) 于本次核对显示 google-genai 3.12.0，要求 Python 3.11+。3.x 迁移说明指出 Developer API 默认 API 版本变为 v1，部分 latest 别名仅在 v1beta 存在。原 Vertex AI 对应的 Gemini platform 与 Developer API 的认证、配额、价格和 API 版本可能不同。

```bash
python -m venv .venv
# 激活虚拟环境后：
python -m pip install google-genai==3.12.0
python -m pip show google-genai
```

此前的 Hermes-lite 接入遇到的三类实际问题是工具签名缺失、文本快捷属性丢失非文本消息、流式协议适配不完整。它们不能仅靠改模型 ID 解决。

## 二、两种认证方式

Developer API 需要与项目绑定的 API key。Gemini platform（原 Vertex AI）通常通过 ADC 和项目/区域认证。在 GCE 中优先使用限制权限的服务账号，开发机可配置本地 ADC；不要把密钥或令牌放进代码、日志或把个人凭据复制到服务器。

以下是两种互斥的 Client 工厂示例；根据自己的项目配置环境变量。代码不会默认运行模型请求。

```python
import os
from google import genai

def make_client(backend: str):
    if backend == "developer":
        return genai.Client(api_key=os.environ["GEMINI_API_KEY"])
    if backend == "platform":
        return genai.Client(
            enterprise=True,
            project=os.environ["GOOGLE_CLOUD_PROJECT"],
            location=os.environ["GOOGLE_CLOUD_LOCATION"],
        )
    raise ValueError("unsupported backend")
```

[SDK 文档](https://googleapis.github.io/python-genai/) 建议明确设置所需后端；旧项目使用 vertexai 参数的代码应按安装版本迁移而不是混用。使用默认客户端时，也要明确 GOOGLE_GENAI_USE_ENTERPRISE、项目与区域，不应假设仅配置项目即可选中云后端。

## 三、文本、多轮和流式

下面是兼容既有 generate_content 工作流的函数结构；只有显式调用才会产生请求。模型使用已确认、已授权的具体 ID。

```python
def generate_text(client, model: str, prompt: str):
    response = client.models.generate_content(
        model=model, contents=prompt
    )
    return response.text

def stream_parts(client, model: str, contents):
    for chunk in client.models.generate_content_stream(
        model=model, contents=contents
    ):
        for candidate in chunk.candidates or []:
            if candidate.content:
                yield from candidate.content.parts or []
```

文本快捷属性不能替代完整响应。处理工具调用时要保留对应 candidate、Content、Part 和调用 ID；若返回空候选、被安全策略阻止或不完整，明确失败，不默认取下标 0。多轮记忆必须保存带角色的历史，而非把两个字符串列表误当作两个角色的消息。

官方目前把 [Interactions API](https://aistudio.google.com/docs/interactions) 推荐给新开发，同时保留既有 generate_content。使用前确认后端、模型、API 版本及数据保留/存储策略，不把 Developer API 的功能直接推断为云后端均可用。

## 四、函数调用与 thought signatures

早期 Gemini 3.x 接入中，第二轮工具调用因 thought_signature 丢失报 400。核心原则：不要重建只有文本的模型消息，也不要伪造签名。对于 generate_content，保留原始模型 Content（含签名，顺序不变），把原用户请求和完整历史、对应工具响应继续提交。并行调用必须逐一关联，不可只执行最后一个。

```python
from google.genai import types

def build_next_history(history, candidate_content, validated_results):
    # validated_results: 已授权执行的结果；调用 ID 与函数名已校验。
    parts = [
        types.Part(function_response=types.FunctionResponse(
            id=call_id, name=name, response={"result": result}
        ))
        for call_id, name, result in validated_results
    ]
    if not parts:
        raise ValueError("no validated tool results")
    return [
        *history,
        candidate_content,
        types.Content(role="user", parts=parts),
    ]
```

工具响应是业务执行结果，而非模型自己编造的数据。先验证 schema、作用对象、权限和结果；未知副作用时停止并核对。对保存或处理已有签名，遵循 [Google thought signatures 文档](https://ai.google.dev/gemini-api/docs/thought-signatures)。Interactions 的状态式模式可管理上下文，非状态式模式需按其专用 thought 步骤协议传递，不能无条件照搬 generate_content 的 Part 格式。

## 五、兼容代理的真正边界

此前为兼容既有 OpenAI 接口框架，曾在独立代理中做协议转换。代理可单独升级测试，但不是免费消除差异；若直接接口满足要求，先不加中间层。代理需有以下回归点：

- OpenAI tool 消息与 Gemini function_response 的角色、工具名称、调用 ID 映射。
- 二进制签名必须无损保存；缓存隔离到用户、会话、模型、轮次和调用。缺失即明确失败，禁止跨会话填充。
- 流式数据按 provider 的实际类型聚合。SDK 的函数参数可能是结构化对象，不能一律做字符串拼接；若协议支持分片，严格按调用索引和 完成信号验证完整性，才执行工具。
- 空消息/不合法角色拒绝或明确规范化；不能静默插入字符改变语义。
- 429、权限错误、部署失败、请求超时与工具实际失败分别记录；回退模型须符合请求上下文、工具协议、数据和授权约束。

离线协议 fixture 建议覆盖多个调用、无签名、签名缺失、空候选、失败工具结果及并行调用。端到端验证仍需在用户明确授权限额后运行。

## 六、模型列表、配额和费用

旧稿的 2026 年 6 月模型列表不再作为选择依据。模型名应从实际项目支持列表或 [模型文档](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/models) 核对；对退役日期、区域、是否支持工具及最大输入/输出分别确认。

截至 2026-12-30，[Gemini Developer API 价格](https://ai.google.dev/gemini-api/docs/pricing) 与 [Google Cloud 模型价格](https://cloud.google.com/model-garden/pricing) 是两套不能混用的账。举例：Cloud 价格页明确 Gemini 3.8 Flash 和 3.7 Flash 的介绍期输入/输出价为每百万 token 0.75/3.75 美元，到 2026-12-31 结束；2027-01-01 起标准价为 1.5/7.5 美元。其他模型、缓存、工具、区域及推理服务价格要分别核对。免费层并非所有模型、工具、地区都适用，也不能把免费额度视为长期承诺。

真实成本应按实际输入、输出（含计费的思考 token）、缓存、工具、运行环境和重试计算，最后除以人工验收通过任务数；分母为 0 时不计算。上线前设置独立预算和硬调用次数限制，保存 SDK、模型、区域和计费日期的快照。
