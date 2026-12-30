---
title: "Agent 开发实践：simple-agent 的循环与工具调用边界"
date: 2026-09-17
publishDate: 2026-09-17
description: "结合 simple-agent 上游接口，分析工具循环、渐进式技能与失败停止条件。区分文档示例和离线可重复验证。"
tags: ["Agent", "Python", "LLM", "Tool-Calling"]
categories: ["技术分享"]
draft: false
aliases: ["/posts/simple-agent-loop-practice"]
lastmod: 2026-12-30
---
本文基于 [satish860/simple-agent 上游文档](https://github.com/satish860/simple-agent)（2026-12-30 重新核对），不是生产级完整实现。上游文档提供 `SimpleAgent`、`run(task)`（单次会话）、`chat(message)`（保持当前对话）及 `max_iterations` 等配置；技能默认先加载描述，按需获取正文。这些是文档可确认的接口，不能据此推断持久记忆、断点恢复或权限审批已达到生产验收。

## 文档接口示例（不默认发请求）

```python
import os
from simple_agent import SimpleAgent

# 依据实际安装版本、账户和成本预算配置。
agent = SimpleAgent(model=os.environ["LITELLM_MODEL"],
                    enable_skills=True, timeout=60, max_iterations=5)
# 调用 run() 会产生模型请求；本次勘误不运行此调用。
```

不要用循环包住所有失败结果再调用 chat()：工具可能已经产生副作用，模型虽报告失败但外部状态已改变。失败、结果未知、正确拒绝须分开。

## 无模型的可复现实验

以下纯 Python 示例将真实模型和工具换成固定观察序列，用于验证停止逻辑，不测试 SDK 或模型能力。

```python
def bounded_loop(observe, limit=3):
    for _ in range(limit):
        result = observe()
        state = result["state"]
        if state in {"success", "unknown", "denied", "fatal"}:
            return result
        if state != "retryable_read":
            return {"state": "fatal"}
    return {"state": "exhausted"}

def sequence(*states):
    values = iter(states)
    return lambda: {"state": next(values)}

assert bounded_loop(sequence("success"))["state"] == "success"
assert bounded_loop(sequence("unknown"))["state"] == "unknown"
assert bounded_loop(sequence("denied"))["state"] == "denied"
assert bounded_loop(sequence("retryable_read", "success"))["state"] == "success"
assert bounded_loop(sequence(*(["retryable_read"] * 3)))["state"] == "exhausted"
```

真实只读操作仍要确认错误类型、次数、超时和预算。写操作结果未知时先查实际状态，不能直接重试。生产级验收需进一步验证工具权限、持久状态、重复副作用、人工中断和外部结果证据，参见 [故障注入评测](/posts/2026-09-18-agent-framework-evaluation-3-failure-evidence/)。

