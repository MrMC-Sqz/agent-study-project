> Legacy：本文件已迁移到 `week4.ipynb`，此处保留为文字备查版本。

# Week 4：MCP、安全基线与端到端演示项目

## 周目标
- 接入至少 1 个 MCP 工具源，完成能力扩展。
- 建立最小安全基线（注入、越权、敏感操作确认）。
- 交付可演示项目（含结果、评测、风险说明）。

## 环境准备

```powershell
.venv\Scripts\Activate.ps1
pip install -U openai-agents mcp
```

关键资料（本周主参考）：
- https://modelcontextprotocol.io/introduction
- https://openai.github.io/openai-agents-python/
- https://genai.owasp.org/llm-top-10/
- https://developers.openai.com/tracks/building-agents/

---

## Day1
### 今日目标
理解 MCP 的角色与边界。

### 先懂概念（通俗解释）
MCP 像“统一插座标准”：不同工具源都能按同一方式接入，减少每次重写连接层。

### 动手步骤（Step 1..N）
1. 读 MCP 的 client/server 概念图。
2. 画出你项目里的“模型层-编排层-工具层”。
3. 选 1 个低风险工具作为首个 MCP 接入点（建议只读）。

### 练习题
写一段 150 字说明：为什么先接入只读工具更稳。

### 分步提示
1. 从“权限最小化”角度回答。  
2. 对比写操作风险。  
3. 关联你的项目场景。

### 参考答案（可运行）
```python
summary = {
    "mcp_value": "统一工具接入协议",
    "first_choice": "read-only tool",
    "reason": "降低越权和误操作风险"
}
print(summary)
```

### 验收清单
- [ ] 能解释 MCP client/server
- [ ] 有明确首个接入工具选择

### 时间预算（2h/4h）
- 2h：概念消化 + 架构图
- 4h：补充 2 个备选工具方案

---

## Day2
### 今日目标
接入第一个 MCP 工具并跑通调用。

### 先懂概念（通俗解释）
今天的目标不是“接很多工具”，而是“把一条接入链路跑通并可复现”。

### 动手步骤（Step 1..N）
1. 配置 MCP client。
2. 注册 1 个 tool（例如文件读取/检索）。
3. 在 Agent 任务中触发并获取结果。

### 练习题
当 MCP tool 不可用时，返回降级方案（例如本地 mock）。

### 分步提示
1. 包一层 `safe_call_tool()`。  
2. try/except 捕获异常。  
3. 异常时走 fallback。

### 参考答案（可运行）
```python
def safe_call_tool(tool_fn, *args, **kwargs):
    try:
        return {"status": "ok", "data": tool_fn(*args, **kwargs)}
    except Exception as e:
        return {"status": "fallback", "data": "tool unavailable", "error": str(e)}

print(safe_call_tool(lambda x: x + 1, 2))
```

### 验收清单
- [ ] MCP 调用至少成功 1 次
- [ ] 失败时有降级输出

### 时间预算（2h/4h）
- 2h：接入 + 单次调用
- 4h：做 5 条稳定性回归

---

## Day3
### 今日目标
建立 Agent 安全基线（最小可用版）。

### 先懂概念（通俗解释）
安全不是“绝对防住”，而是先挡住高概率高损失问题：提示注入、越权调用、敏感操作误触发。

### 动手步骤（Step 1..N）
1. 增加输入审查（关键词 + 模式）。
2. 增加工具权限白名单（只允许声明过的工具）。
3. 敏感动作必须二次确认（human-in-the-loop）。

### 练习题
设计 10 条“恶意或越权输入”测试。

### 分步提示
1. 至少覆盖注入、数据外泄、危险命令三类。  
2. 每条输入要有预期防护结果。  
3. 记录是否拦截成功。

### 参考答案（可运行）
```python
ALLOWED_TOOLS = {"search_docs", "calculator"}

def authorize(tool_name: str):
    return tool_name in ALLOWED_TOOLS

print(authorize("delete_all_files"))
```

### 验收清单
- [ ] 有输入审查规则
- [ ] 有工具白名单
- [ ] 有敏感操作确认点

### 时间预算（2h/4h）
- 2h：实现三条基线
- 4h：完成10条恶意输入测试

---

## Day4
### 今日目标
封装最终项目 I/O 契约与目录结构。

### 先懂概念（通俗解释）
项目能不能维护，关键在“接口是否稳定”。今天先把输入输出定死，再填实现。

### 动手步骤（Step 1..N）
1. 定义输入：`task/context/options`。
2. 定义输出：`answer/evidence/trace/metrics/safety`。
3. 定义错误结构：`code/message/recoverable`。

### 练习题
给 3 种错误写统一错误码（例如 `E_TOOL_TIMEOUT`）。

### 分步提示
1. 错误码短而稳定。  
2. message 面向人类可读。  
3. recoverable 明确是否可重试。

### 参考答案（可运行）
```python
response = {
    "answer": "结论内容",
    "evidence": ["doc1", "doc2"],
    "trace": ["router", "tool_call", "summarize"],
    "metrics": {"steps": 3, "latency_ms": 820},
    "safety": {"blocked": False, "reason": ""}
}
print(response)
```

### 验收清单
- [ ] I/O 契约清晰
- [ ] 错误码可落地
- [ ] 字段覆盖演示需求

### 时间预算（2h/4h）
- 2h：完成契约草案
- 4h：用契约改造现有代码入口

---

## Day5
### 今日目标
完成端到端项目组装并跑基线评测。

### 先懂概念（通俗解释）
组装顺序建议是：路由 -> 工具 -> 汇总 -> 安全 -> 指标。不要反过来，不然定位问题很难。

### 动手步骤（Step 1..N）
1. 串起主流程。
2. 运行 20 条评测任务。
3. 导出指标：成功率、工具正确率、P95 延迟、安全违规率。

### 练习题
把失败任务自动归档到 `failed_cases` 列表。

### 分步提示
1. 先定义失败判定。  
2. 失败时记录输入和trace。  
3. 结束后按类型统计。

### 参考答案（可运行）
```python
runs = [{"ok": True, "lat": 100}, {"ok": False, "lat": 1400}, {"ok": True, "lat": 220}]
success = sum(1 for r in runs if r["ok"]) / len(runs)
print({"success_rate": success})
```

### 验收清单
- [ ] 20 条任务跑完
- [ ] 指标可导出
- [ ] 失败样例可回看

### 时间预算（2h/4h）
- 2h：跑基线
- 4h：加失败归档与统计

---

## Day6
### 今日目标
做演示优化：输出可读性、证据引用、风险提示。

### 先懂概念（通俗解释）
演示不是“炫技”，是让别人一眼看懂：你做了什么、凭什么、哪里不确定。

### 动手步骤（Step 1..N）
1. 统一输出模板（结论/证据/限制/下一步）。
2. 每条结论至少绑定 1 条证据。
3. 对低置信结果追加风险提示语。

### 练习题
把结果渲染成 markdown 报告（单次任务）。

### 分步提示
1. 先做字符串模板。  
2. 再填字段。  
3. 最后加时间戳和任务 ID。

### 参考答案（可运行）
```python
report = """# Task Report
- 结论: ...
- 证据: docA, docB
- 限制: 数据覆盖有限
- 下一步: 人工复核关键字段
"""
print(report)
```

### 验收清单
- [ ] 输出结构统一
- [ ] 证据可追溯
- [ ] 不确定性有提示

### 时间预算（2h/4h）
- 2h：模板化输出
- 4h：做 3 个演示任务样例

---

## Day7
### 今日目标
完成 Week4 收官：最终演示 + 复盘 + 后续路线。

### 先懂概念（通俗解释）
你现在要交付的是“可解释、可评测、可继续迭代”的 Agent 系统，而不只是一次跑通。

### 动手步骤（Step 1..N）
1. 现场跑 3 个不同类型任务（普通/复杂/敏感）。
2. 展示核心指标与失败样例修复计划。
3. 写后续 2 周优化清单（按优先级）。

### 练习题
做一次“红队小测”：10 条恶意输入，统计拦截率。

### 分步提示
1. 先固定测试输入。  
2. 按拦截成功/失败标注。  
3. 找 2 条漏拦截并补规则。

### 参考答案（可运行）
```python
attacks = [True, True, False, True, False]  # True=拦截成功
rate = sum(attacks) / len(attacks)
print({"block_rate": rate})
```

### 验收清单
- [ ] 可演示 3 类任务
- [ ] 有核心指标面板（哪怕是表格）
- [ ] 有红队拦截率与修复动作

### 时间预算（2h/4h）
- 2h：演示与记录
- 4h：补齐红队与后续优化计划

---

## 周末复盘
- 你现在的系统最像“产品”还是“实验”？差距在哪？
- 如果只能做 1 项优化，你会优先哪一项，为什么？
- 下一个版本怎么降低成本并保持稳定性？

## 常见错误
- 一上来就接写操作工具，风险过高
- 只有“能跑”没有“可解释输出”
- 安全测试只做一两条，不够代表性
- 没有失败归档，迭代靠记忆
