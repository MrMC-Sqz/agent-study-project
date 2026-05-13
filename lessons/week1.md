> Legacy：本文件已迁移到 `week1.ipynb`，此处保留为文字备查版本。

# Week 1：Agent 基础与单 Agent 最小闭环

## 周目标
- 搞清楚 Agent 和普通聊天程序的区别。
- 学会 JSON schema 风格的工具定义与调用循环。
- 做出一个可运行的单 Agent（含重试、停止条件、日志）。

## 环境准备

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -U openai pydantic rich
```

环境变量（云模型优先）：

```powershell
$env:OPENAI_API_KEY="你的key"
```

本地替代（可选）：`ollama` + 本地模型，保留相同工具接口。

关键资料（本周主参考）：
- https://www.anthropic.com/engineering/building-effective-agents
- https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/
- https://platform.openai.com/docs/guides/function-calling
- https://docs.langchain.com/oss/python/langgraph/quickstart

---

## Day1
### 今日目标
理解“Agent 的最小三件套”：模型、工具、控制循环。

### 先懂概念（通俗解释）
把 Agent 想成“会用工具的实习生”。模型负责思考，工具负责动手，控制循环像主管，决定“继续做还是收工”。

### 动手步骤（Step 1..N）
1. 新建 `day1_min_agent.py`。
2. 写一个纯本地版“伪 Agent 循环”（不连 API）。
3. 打印每一步状态（thought、action、observation）。

### 练习题
把“计算 19*23 再加 15”拆成两步，输出每一步中间结果。

### 分步提示
1. 先写 `plan()` 返回步骤列表。  
2. 再写 `act()` 执行一步。  
3. 用 `for step in plan:` 串起来。

### 参考答案（可运行）
```python
steps = ["19*23", "+15"]
value = None
for i, s in enumerate(steps, 1):
    if i == 1:
        value = eval(s)
    else:
        value = value + int(s.replace("+", ""))
    print(f"step{i}: {s} -> {value}")
print("final:", value)
```

### 验收清单
- [ ] 能输出步骤与中间结果
- [ ] 能解释谁负责“思考/执行/控制”

### 时间预算（2h/4h）
- 2h：完成示例 + 练习题
- 4h：补读 Anthropic 文章并写 5 条学习笔记

---

## Day2
### 今日目标
掌握 JSON schema 风格工具定义。

### 先懂概念（通俗解释）
工具 schema 就是“工具说明书”。写清参数类型，模型才不容易乱传参数。

### 动手步骤（Step 1..N）
1. 写 `calculator` 工具 schema（a、b、op）。
2. 用 Pydantic 校验参数。
3. 模拟错误输入并返回可读报错。

### 练习题
给 `calculator` 增加 `divide by zero` 防护。

### 分步提示
1. `op` 只能是 `add/sub/mul/div`。  
2. `div` 时判断 `b == 0`。  
3. 抛出友好错误文本。

### 参考答案（可运行）
```python
from pydantic import BaseModel, Field
from typing import Literal

class CalcArgs(BaseModel):
    a: float = Field(...)
    b: float = Field(...)
    op: Literal["add", "sub", "mul", "div"]

def calculator(a: float, b: float, op: str):
    if op == "add": return a + b
    if op == "sub": return a - b
    if op == "mul": return a * b
    if b == 0: raise ValueError("division by zero")
    return a / b

args = CalcArgs(a=8, b=2, op="div")
print(calculator(**args.model_dump()))
```

### 验收清单
- [ ] 参数校验生效
- [ ] 错误输入有清晰提示

### 时间预算（2h/4h）
- 2h：完成 schema + 校验
- 4h：把工具改成可扩展字典路由

---

## Day3
### 今日目标
跑通第一次云模型工具调用（function calling）。

### 先懂概念（通俗解释）
模型不会“直接执行函数”，它会先“提议调用”，你的程序再真正调用工具并把结果喂回模型。

### 动手步骤（Step 1..N）
1. 定义 `tools`（JSON schema）。
2. 调用模型，读取 `tool_calls`。
3. 执行本地函数并回传结果。

### 练习题
让模型连续调用两次工具完成“先乘后加”。

### 分步提示
1. 检查返回里是否有工具调用。  
2. 每次调用后 append 一条 `tool` 消息。  
3. 循环直到模型给自然语言答案。

### 参考答案（可运行）
```python
from openai import OpenAI
import json

client = OpenAI()

def calculator(a: float, b: float, op: str):
    return {"add": a+b, "sub": a-b, "mul": a*b, "div": a/b}[op]

tools = [{
    "type": "function",
    "function": {
        "name": "calculator",
        "description": "Do basic math",
        "parameters": {
            "type": "object",
            "properties": {
                "a": {"type": "number"},
                "b": {"type": "number"},
                "op": {"type": "string", "enum": ["add", "sub", "mul", "div"]}
            },
            "required": ["a", "b", "op"]
        }
    }
}]

messages = [{"role": "user", "content": "计算 19*23 再加 15"}]
for _ in range(4):
    r = client.chat.completions.create(model="gpt-4.1-mini", messages=messages, tools=tools)
    m = r.choices[0].message
    messages.append({"role": "assistant", "content": m.content or "", "tool_calls": m.tool_calls})
    if not m.tool_calls:
        print(m.content)
        break
    for tc in m.tool_calls:
        args = json.loads(tc.function.arguments)
        out = calculator(**args)
        messages.append({"role": "tool", "tool_call_id": tc.id, "content": str(out)})
```

### 验收清单
- [ ] 能看到至少一次 `tool_calls`
- [ ] 能正确回传工具结果
- [ ] 最终答案由模型自然语言给出

### 时间预算（2h/4h）
- 2h：跑通一次完整循环
- 4h：加失败重试与异常兜底

---

## Day4
### 今日目标
给 Agent 加“停止条件”和“最大步数”。

### 先懂概念（通俗解释）
不设停止条件的 Agent 容易“话痨式空转”。`max_steps` 是最实用的保险丝。

### 动手步骤（Step 1..N）
1. 在 Day3 代码中加 `max_steps`。
2. 增加 `done` 判定（无工具调用则结束）。
3. 超步数后返回结构化错误。

### 练习题
统计每次任务的步骤数，打印 `task_id` + `steps`。

### 分步提示
1. 封装成 `run_agent(task: str) -> dict`。  
2. 返回 `{"status": "...", "steps": n, "answer": ...}`。  
3. 超步数时 `status="max_steps_exceeded"`。

### 参考答案（可运行）
```python
def run_agent(task: str, max_steps: int = 4):
    steps = 0
    answer = ""
    while steps < max_steps:
        steps += 1
        # 这里替换为真实 LLM/tool loop
        if steps == 3:
            answer = f"done: {task}"
            return {"status": "ok", "steps": steps, "answer": answer}
    return {"status": "max_steps_exceeded", "steps": steps, "answer": answer}

print(run_agent("计算并解释结果"))
```

### 验收清单
- [ ] 有统一返回结构
- [ ] 超步数能优雅退出

### 时间预算（2h/4h）
- 2h：加 max_steps 与状态码
- 4h：加超时控制和任务取消

---

## Day5
### 今日目标
引入最小日志与可观测思维。

### 先懂概念（通俗解释）
没有日志就像“闭眼开车”。先记录输入、工具参数、输出、错误，后面调试会省很多时间。

### 动手步骤（Step 1..N）
1. 用 `rich` 打印每一步日志。
2. 记录 `task_id`、`step`、`tool`、`latency_ms`。
3. 把失败原因分成 3 类：参数错/工具错/模型错。

### 练习题
统计最近 10 次任务里，哪种失败最多。

### 分步提示
1. 先用列表保存事件。  
2. 失败时写 `error_type`。  
3. 最后按类型计数。

### 参考答案（可运行）
```python
events = [
    {"error_type": "tool_error"},
    {"error_type": "arg_error"},
    {"error_type": "tool_error"},
]
counter = {}
for e in events:
    k = e["error_type"]
    counter[k] = counter.get(k, 0) + 1
print(counter)
```

### 验收清单
- [ ] 每步有日志
- [ ] 错误有分类
- [ ] 可输出简单统计

### 时间预算（2h/4h）
- 2h：完成事件日志
- 4h：日志写入 jsonl 文件并可回放

---

## Day6
### 今日目标
接入 LangGraph 的最小图，理解 state + node + edge。

### 先懂概念（通俗解释）
LangGraph 像“可视化流程图的代码版”：每个节点做一件事，边决定下一步去哪。

### 动手步骤（Step 1..N）
1. 安装并创建 `StateGraph`。
2. 写 `plan_node` 和 `finish_node`。
3. 编译图并运行一次。

### 练习题
加一个 `guard_node`：当问题包含“删除/转账”时直接拒绝。

### 分步提示
1. 在 state 里保留 `user_input`。  
2. `guard_node` 返回 `allowed: bool`。  
3. 按 `allowed` 做条件路由。

### 参考答案（可运行）
```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class S(TypedDict):
    user_input: str
    result: str

def plan_node(state: S):
    return {"result": f"已处理: {state['user_input']}"}

g = StateGraph(S)
g.add_node("plan", plan_node)
g.add_edge(START, "plan")
g.add_edge("plan", END)
app = g.compile()
print(app.invoke({"user_input": "hello"}))
```

### 验收清单
- [ ] 图能成功编译和执行
- [ ] 能解释 node 和 edge 的职责

### 时间预算（2h/4h）
- 2h：最小图跑通
- 4h：加 guard 条件路由

---

## Day7
### 今日目标
完成 Week1 整合：单 Agent + 工具 + 限步 + 日志 + guard。

### 先懂概念（通俗解释）
今天做“拼装日”。把前 6 天的零件装成一台可跑、可看、可调的最小机器。

### 动手步骤（Step 1..N）
1. 整理统一入口 `run(task)`。
2. 加 10 条测试任务（简单到中等）。
3. 输出成功率和 Top 错误类型。

### 练习题
把系统提示词改成“先计划后执行”，比较成功率变化。

### 分步提示
1. 固定测试集，不要边测边改题。  
2. 记录修改前后指标。  
3. 只改一个变量（提示词）。

### 参考答案（可运行）
```python
tasks = ["2+2", "19*23+15", "解释 3 个步骤", "查询并总结(可mock)"]
ok = 0
for t in tasks:
    # 替换成你的 run(t)
    result = {"status": "ok"}
    ok += 1 if result["status"] == "ok" else 0
print("success_rate=", ok/len(tasks))
```

### 验收清单
- [ ] 有统一入口函数
- [ ] 有最小评测结果
- [ ] 能说清你系统的 3 个薄弱点

### 时间预算（2h/4h）
- 2h：整合并跑 10 条任务
- 4h：补齐提示词 A/B 对比记录

---

## 周末复盘
- 本周你最稳定的能力是什么？（建议写 3 条）
- 本周最常见失败类型是什么？（至少 2 类）
- 下周进入多 Agent 前，你要先修哪一个短板？

## 常见错误
- 把工具 schema 写太松，导致参数漂移
- 没有 `max_steps`，任务空转
- 没有结构化日志，无法复盘失败
- 把“计划”与“执行”混在一个超长提示里，难调优
