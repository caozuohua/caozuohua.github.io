---
title: "Playwright 浏览器自动化实战：定位、Mock、Trace 与 CI"
date: 2026-08-11
publishDate: 2026-08-11
description: "聚焦可复用的 Python Playwright 测试：稳定定位、隔离输入、离线网络 Mock、失败验证和 CI，避免过期安装参数及假登录示例。"
tags: ["Playwright", "Python", "Browser Automation", "E2E Testing", "Web Scraping"]
categories: ["技术教程"]
draft: false
aliases:
  - "/posts/playwright-complete-guide/"
  - "/posts/2026-09-13-playwright-guide/"
lastmod: 2026-12-30
---

> 2026-12-30 按官方文档更新安装、测试和 CI。示例只使用自造 HTML 与拦截响应，不登录真实网站。本次校验了 Python 语法和本地库接口；由于浏览器二进制下载受限，未实际执行浏览器测试。

## 一、安装与版本

Playwright 的 Python API 支持 Chromium、Firefox 和 WebKit。库版本与浏览器二进制需要对应；升级后重新安装匹配浏览器。按 [官方安装及浏览器文档](https://playwright.dev/python/docs/browsers) 核对 Python/系统要求，Linux CI 用 --with-deps 安装所需依赖。

```bash
python -m venv .venv
# 激活虚拟环境后执行
python -m pip install playwright pytest-playwright
python -m playwright install chromium
python -m playwright --version
```

缓存位置可以用 PLAYWRIGHT_BROWSERS_PATH 指定；网络失败查官方支持的下载配置，不使用不存在的 --driver-path 参数。将实际验证的版本写进 requirements 或 lockfile。

## 二、最小可复用示例：不用网站和账号

以下脚本以静态页面模拟输入和确认，访问的是被拦截的虚构 URL，唯一的副作用是本地浏览器中的 DOM 更新。

```python
from playwright.sync_api import sync_playwright, expect

HTML = """<label for='query'>关键词</label>
<input id='query'><button id='search'>查询</button>
<div role='status'></div>
<script>
document.querySelector('#search').onclick = () => {
  document.querySelector('[role=status]').textContent =
    '结果：' + document.querySelector('#query').value;
};
</script>"""

with sync_playwright() as p:
    browser = p.chromium.launch()
    try:
        page = browser.new_page()
        page.route("https://demo.test/**", lambda route: route.fulfill(
            status=200, content_type="text/html", body=HTML))
        page.goto("https://demo.test/")
        page.get_by_label("关键词").fill("Agent")
        page.get_by_role("button", name="查询").click()
        expect(page.get_by_role("status")).to_have_text("结果：Agent")
    finally:
        browser.close()
```

同步接口适合单条任务，异步接口用于受控的并发场景；勿仅因为可以并发就提高并发量。角色与可见名称、label、test ID 更适合用户可见行为；CSS 是备选，XPath 复杂路径易随结构变化失效。自动等待不是业务验收，动作后仍需要断言。

## 三、网络 Mock 和失败路径

可以在独立上下文里通过 page.route 拦截测试域名、返回固定 JSON 或 500 响应。测试不可仅验证“点击成功”；分别测试成功、无结果、服务失败、超时、登录过期和页面结构变化。被拒绝时停止，不能把空页面误报为成功。

监听 request/response 用于排查时，记录白名单域名、方法、状态和耗时即可，不打印认证头、含敏感字段的 URL、Cookie 或个人数据。

## 四、pytest 与 Trace

[官方 pytest 插件](https://playwright.dev/python/docs/test-runners) 提供 page fixture，每项测试可在独立上下文运行。通过插件的 tracing 参数获取失败的 Trace 文件，不使用不存在的 pytest.currentTest()。Trace 包含页面、网络与截图，保存前检查是否含敏感内容。

```bash
pytest tests/ --browser chromium --tracing retain-on-failure
python -m playwright show-trace path/to/trace.zip
```

## 五、CI 配置示例

安装 Python 依赖后，使用对应版本 CLI 安装浏览器。不要使用已不推荐的历史 Playwright Action，也不需要 Java。

```yaml
name: Browser tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: pip install -r requirements.txt
      - run: python -m playwright install --with-deps chromium
      - run: pytest tests/ --browser chromium --tracing retain-on-failure
```

requirements.txt 应锁定 Playwright 和 pytest 插件版本；Docker 镜像也要与所用包版本匹配。失败时保留脱敏输出、排查 404/超时/定位歧义，而不是重试直到绿色。

## 六、Agent 调用浏览器的可靠边界

基于用户可见页面与允许的工具操作，确认对象、授权、实际状态后再执行。真实提交、登录、验证码与支付等必须遵守站点及用户授权。浏览器自动化不用于规避访问限制；用户未确认执行时停在预览。用真实结果（目标状态、记录 ID 或校验结果）定义成功，不以脚本无异常或模型自述代替。
