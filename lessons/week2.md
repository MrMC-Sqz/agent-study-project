> Legacy：本文件已迁移到 `week2.ipynb`，此处保留为文字备查版本。

# Week 2：LangGraph 编排与 AutoGen 多 Agent 协作

## 周目标
- 把“单 Agent 脚本”升级成“可编排工作流”。
- 掌握状态建模、条件路由、并行分支。
- 完成 3 角色最小协作（Planner / Worker / Reviewer）。

## 环境准备

```powershell
.venv\Scripts\Activate.ps1
pip install -U langgraph langchain autogen-agentchat pydantic
```

关键资料（本周主参考）：
- https://docs.langchain.com/oss/python/langgraph/workflows-agents
- https://docs.langchain.com/oss/python/langgraph/thinking-in-langgraph
- https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/quickstart.html
- https://docs.llamaindex.ai/en/stable/understanding/agent/

---

## Day1
### 今日目标
建立“状态先行”的图编排思维。

### 先懂概念（通俗解释）
多 Agent 失败常见原因不是模型差，而是“状态乱”。先定义状态，再写节点，最后连边。

### 动手步骤（Step 1..N）
1. 定义 `WorkflowState`（task、plan、draft、review、status）。
2. 写空节点（只返回固定字符串）。
3. 跑通 `START -> planner -> worker -> reviewer -> END`。

### 练习题
给 state 加 `attempt` 字段，记录第几次重试。

### 分步提示
1. 用 TypedDict 或 Pydantic。  
2. 节点返回时更新 `attempt`。  
3. 初始值从 0 开始。

### 参考答案（可运行）
```python
from typing import TypedDict

class WorkflowState(TypedDict):
    task: str
    plan: str
    draft: str
    review: str
    status: str
    attempt: int
```

### 验收清单
- [ ] 状态字段清晰且不重复
- [ ] 流程节点顺序可解释

### 时间预算（2h/4h）
- 2h：状态定义 + 空流程
- 4h：加最小重试字段和打印

---

## Day2
### 今日目标
掌握条件路由（if/else 分支）。

### 先懂概念（通俗解释）
路由就是“把不同问题送到不同工位”。简单任务直达，复杂任务多走一步。

### 动手步骤（Step 1..N）
1. 写 `router_node` 判断任务复杂度（长度/关键词）。
2. `simple_path` 直接执行；`complex_path` 先规划再执行。
3. 输出最终走了哪条路径。

### 练习题
增加一个 `unsafe_path`，遇到敏感词直接拒绝。

### 分步提示
1. 先写关键词列表。  
2. `router_node` 返回 `route`。  
3. 条件边读取 `route`。

### 参考答案（可运行）
```python
def route(task: str):
    if any(k in task for k in ["删除", "转账", "drop table"]):
        return "unsafe_path"
    if len(task) < 20:
        return "simple_path"
    return "complex_path"

print(route("帮我总结这段文字"))
```

### 验收清单
- [ ] 至少 3 条分支可命中
- [ ] 敏感任务可被拦截

### 时间预算（2h/4h）
- 2h：完成 3 路由
- 4h：补充 10 条路由测试样例

---

## Day3
### 今日目标
学会并行分支（parallel branches）与合并。

### 先懂概念（通俗解释）
并行像“同时派两个人查资料”：快，但要有合并规则，不然答案打架。

### 动手步骤（Step 1..N）
1. 同时跑 `worker_a` 和 `worker_b`。
2. 写 `merge_node` 合并结果。
3. 冲突时用简单规则（优先引用更具体证据）。

### 练习题
若两个分支结论冲突，输出“冲突清单”。

### 分步提示
1. 分支输出统一结构。  
2. 合并时逐字段比较。  
3. 冲突项放进 `conflicts` 列表。

### 参考答案（可运行）
```python
left = {"answer": "A", "evidence": ["x"], "confidence": 0.6}
right = {"answer": "B", "evidence": ["x", "y"], "confidence": 0.8}

merged = right if right["confidence"] >= left["confidence"] else left
conflicts = [] if left["answer"] == right["answer"] else ["answer"]
print(merged, conflicts)
```

### 验收清单
- [ ] 并行分支都执行
- [ ] 有可解释的合并规则

### 时间预算（2h/4h）
- 2h：并行 + 合并跑通
- 4h：做冲突处理和日志

---

## Day4
### 今日目标
用 AutoGen 跑通最小多角色协作。

### 先懂概念（通俗解释）
LangGraph 更像流程图，AutoGen 更像“团队聊天室”。一个控流程，一个控对话协作。

### 动手步骤（Step 1..N）
1. 创建 `Planner`、`Worker`、`Reviewer` 三个角色。
2. 设定每个角色的 system prompt（短且明确）。
3. 让三者围绕同一任务协作 1 轮。

### 练习题
给 Reviewer 增加“必须指出 1 个风险点”的规则。

### 分步提示
1. 角色职责只写一件核心事。  
2. 输出格式固定（要点列表）。  
3. 限制轮次防止空转。

### 参考答案（可运行）
注：此示例依赖 API Key。
```python
# 伪最小示例，按 AutoGen 文档替换具体类名
task = "为学习者设计一个7天入门Agent训练营"
planner = "先拆任务"
worker = "按拆分执行"
reviewer = "指出风险并给改进建议"
print(task, planner, worker, reviewer)
```

### 验收清单
- [ ] 三角色职责不重叠
- [ ] 输出格式统一
- [ ] 轮次可控

### 时间预算（2h/4h）
- 2h：最小协作跑通
- 4h：加工具调用与停止条件

---

## Day5
### 今日目标
在多 Agent 流程里加入“失败回退”。

### 先懂概念（通俗解释）
回退就是“这版不行，退回上一步重做”，不是整条流程重来。

### 动手步骤（Step 1..N）
1. Reviewer 评估后返回 `pass/fail`。
2. fail 时回到 Worker，attempt+1。
3. 超过阈值则终止并输出失败原因。

### 练习题
把失败原因细分为：证据不足/逻辑跳跃/格式错误。

### 分步提示
1. fail 时必须带 `reason`。  
2. attempt 上限建议 2 或 3。  
3. 终止时输出完整轨迹摘要。

### 参考答案（可运行）
```python
attempt, max_attempt = 0, 2
status = "fail"
while attempt < max_attempt and status == "fail":
    attempt += 1
    status = "pass" if attempt == 2 else "fail"
print({"status": status, "attempt": attempt})
```

### 验收清单
- [ ] fail 可回退
- [ ] 有重试上限
- [ ] 失败原因可追踪

### 时间预算（2h/4h）
- 2h：回退机制跑通
- 4h：加失败分类统计

---

## Day6
### 今日目标
统一 LangGraph 与 AutoGen 的接口层。

### 先懂概念（通俗解释）
你可以把“谁来编排”做成可切换：同一输入输出契约，底层可换 LangGraph 或 AutoGen。

### 动手步骤（Step 1..N）
1. 定义统一函数：`solve(task) -> {answer, trace, status}`。
2. 做 `backend="langgraph|autogen"` 开关。
3. 跑同一任务，比较两种 backend 输出差异。

### 练习题
记录两种 backend 的耗时和步骤数，生成对比表。

### 分步提示
1. 先统一返回字段。  
2. backend 只在内部切换。  
3. 对外 API 不改。

### 参考答案（可运行）
```python
def solve(task: str, backend: str = "langgraph"):
    if backend == "langgraph":
        return {"status": "ok", "answer": f"LG:{task}", "trace": ["router", "worker"]}
    return {"status": "ok", "answer": f"AG:{task}", "trace": ["planner", "reviewer"]}

print(solve("比较两种方案", "autogen"))
```

### 验收清单
- [ ] 对外接口统一
- [ ] backend 可切换
- [ ] 有基础对比数据

### 时间预算（2h/4h）
- 2h：接口统一
- 4h：增加 benchmark 小脚本

---

## Day7
### 今日目标
完成 Week2 整合：可路由、多角色、可回退的工作流。

### 先懂概念（通俗解释）
今天把“图编排”和“多角色协作”合成一个稳定骨架，为 Week3 的评测和观测做准备。

### 动手步骤（Step 1..N）
1. 跑 10 条任务（简单/复杂/敏感）。
2. 输出分支命中率、回退次数、成功率。
3. 写 1 页复盘：最容易失效的是哪一段。

### 练习题
把敏感任务的拒绝文案做成统一模板（含原因与替代建议）。

### 分步提示
1. 模板字段：`原因/风险/可做替代`。  
2. 敏感词命中后直接返回模板。  
3. 不进入执行节点。

### 参考答案（可运行）
```python
def reject_template(reason: str):
    return {
        "status": "rejected",
        "reason": reason,
        "suggestion": "请改成只读查询或先提供人工确认"
    }
print(reject_template("命中高风险操作关键词"))
```

### 验收清单
- [ ] 10 条任务跑完并有统计
- [ ] 敏感任务有统一拒绝模板
- [ ] 复盘明确下周要修的 2 个问题

### 时间预算（2h/4h）
- 2h：跑批与统计
- 4h：完成整周复盘文档

---

## 周末复盘
- 你现在能否解释：LangGraph 和 AutoGen 分别适合什么场景？
- 你的流程里最脆弱的节点是哪一个，为什么？
- 下周做评测前，你需要先固定哪些输入输出契约？

## 常见错误
- 角色职责写太宽，导致相互抢活
- 路由条件模糊，分支命中不稳定
- 失败回退没有上限，进入循环
- 合并节点没有冲突规则，最终结论漂移
