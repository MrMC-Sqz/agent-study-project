> Legacy：本文件已迁移到 `week3.ipynb`，此处保留为文字备查版本。

# Week 3：RAG/记忆、评测与可靠性

## 周目标
- 给 Agent 加检索与记忆，减少“无根据回答”。
- 建立最小评测集与自动回归流程。
- 用观测数据定位失败原因，而不是靠猜。

## 环境准备

```powershell
.venv\Scripts\Activate.ps1
pip install -U llama-index chromadb pandas promptfoo
```

关键资料（本周主参考）：
- https://docs.llamaindex.ai/en/stable/module_guides/deploying/agents/
- https://docs.llamaindex.ai/en/stable/understanding/workflows/observability/
- https://platform.openai.com/docs/guides/agent-evals
- https://docs.langchain.com/oss/python/langchain/evals
- https://www.promptfoo.dev/docs/getting-started/

---

## Day1
### 今日目标
理解“为什么 Agent 需要 RAG/记忆”。

### 先懂概念（通俗解释）
模型像“临场发挥”，RAG 像“开卷考试”。给它可靠资料，答案更稳、更可追溯。

### 动手步骤（Step 1..N）
1. 准备 5-10 段本地知识文本。
2. 写最小检索函数（关键词命中也可以）。
3. 把检索结果拼到 prompt 后再回答。

### 练习题
对同一问题，比较“无检索”和“有检索”两版答案。

### 分步提示
1. 固定同一个问题。  
2. 保留两版输出。  
3. 人工标注哪版更有证据。

### 参考答案（可运行）
```python
kb = ["LangGraph 用于状态图编排", "AutoGen 适合多角色协作", "RAG 用于注入外部知识"]

def retrieve(query: str):
    return [x for x in kb if any(k in x for k in query.split())][:2]

q = "LangGraph 协作"
print("evidence:", retrieve(q))
```

### 验收清单
- [ ] 有最小知识库
- [ ] 能把检索结果拼入上下文
- [ ] 能做前后对比

### 时间预算（2h/4h）
- 2h：检索流程跑通
- 4h：替换为向量检索

---

## Day2
### 今日目标
搭建向量检索（Embedding + TopK）。

### 先懂概念（通俗解释）
关键词匹配像“字面查找”，向量检索像“语义查找”，更容易找到同义表达。

### 动手步骤（Step 1..N）
1. 建立向量库（可用 Chroma/LlamaIndex）。
2. 插入你的学习资料。
3. 查询并输出 top-k 文本。

### 练习题
调整 `k=1/3/5`，观察答案质量变化。

### 分步提示
1. 固定问题集（至少 5 条）。  
2. 每个 k 记录正确率。  
3. 找“召回太少/太多”的平衡点。

### 参考答案（可运行）
```python
def topk(items, k):
    return items[:k]

docs = ["A", "B", "C", "D", "E"]
for k in [1, 3, 5]:
    print(k, topk(docs, k))
```

### 验收清单
- [ ] 可返回 top-k
- [ ] 能解释 k 对质量/噪声的影响

### 时间预算（2h/4h）
- 2h：向量检索最小版
- 4h：加重排策略（rerank）

---

## Day3
### 今日目标
实现会话记忆（短期记忆窗口）。

### 先懂概念（通俗解释）
记忆不是“保存全部历史”，而是“保留当前任务有用的信息”。

### 动手步骤（Step 1..N）
1. 维护最近 N 轮对话窗口。
2. 每轮提取关键信息（实体、约束、目标）。
3. 超长时做摘要替换。

### 练习题
让 Agent 在第 6 轮还能记住第 1 轮的关键约束。

### 分步提示
1. 先定义 `memory_state`。  
2. 每轮都更新 `constraints`。  
3. 摘要要保留关键数字和名词。

### 参考答案（可运行）
```python
memory = {"constraints": []}
def update_memory(text: str):
    if "必须" in text:
        memory["constraints"].append(text)

update_memory("必须在3步内完成")
update_memory("输出必须是JSON")
print(memory)
```

### 验收清单
- [ ] 有窗口策略
- [ ] 有关键约束抽取
- [ ] 有超长摘要策略

### 时间预算（2h/4h）
- 2h：窗口记忆
- 4h：结构化记忆（实体/约束/偏好）

---

## Day4
### 今日目标
建立最小评测集（20 条）和指标。

### 先懂概念（通俗解释）
没有评测，优化就是“玄学”；有评测，优化才是“工程”。

### 动手步骤（Step 1..N）
1. 建 20 条任务（简单/中等/复杂各约 1/3）。
2. 给每条任务定义期望（关键点，不必唯一答案）。
3. 统计成功率、工具正确率、平均步数。

### 练习题
给每条任务加 `failure_type` 标注字段。

### 分步提示
1. 先用 CSV 保存。  
2. 字段至少：id/task/expect/tier。  
3. 跑完后回写 result 字段。

### 参考答案（可运行）
```python
eval_set = [
    {"id": 1, "task": "19*23+15", "expect": "452", "tier": "easy"},
    {"id": 2, "task": "总结三点", "expect": "3 bullets", "tier": "medium"},
]
print("size=", len(eval_set))
```

### 验收清单
- [ ] 20 条任务齐全
- [ ] 指标可自动计算
- [ ] 任务分层合理

### 时间预算（2h/4h）
- 2h：先建 10 条
- 4h：补齐 20 条并跑一轮

---

## Day5
### 今日目标
接入自动评测（可用 OpenAI Evals / LangChain Evals / Promptfoo）。

### 先懂概念（通俗解释）
自动评测不是替代人工，而是先快速筛问题，再人工看关键失败样例。

### 动手步骤（Step 1..N）
1. 选择一条评测链路（推荐 Promptfoo 起步）。
2. 固定同一批任务，跑基线分数。
3. 修改一个变量（比如提示词）再跑，对比差异。

### 练习题
实现“分数下降超过 5% 则报警”。

### 分步提示
1. 先保存 baseline。  
2. 新结果减 baseline。  
3. 阈值触发打印警告。

### 参考答案（可运行）
```python
baseline = 0.82
new_score = 0.74
if baseline - new_score > 0.05:
    print("ALERT: regression detected")
```

### 验收清单
- [ ] 能跑自动评测
- [ ] 有基线分数
- [ ] 有回归报警规则

### 时间预算（2h/4h）
- 2h：单次评测
- 4h：做两轮 A/B 对比

---

## Day6
### 今日目标
增强观测：记录 trace 与失败归因。

### 先懂概念（通俗解释）
trace 是“任务回放录像”，让你知道每一步为什么走成这样。

### 动手步骤（Step 1..N）
1. 每步记录：输入、输出、耗时、状态。
2. 失败记录 `failure_type` 与 `node_name`。
3. 统计 Top3 失败节点。

### 练习题
输出一个“失败热力表”（节点 -> 失败次数）。

### 分步提示
1. 先存到列表。  
2. 再按节点分组计数。  
3. 最后排序取前三。

### 参考答案（可运行）
```python
traces = [
    {"node": "router", "ok": False},
    {"node": "worker", "ok": False},
    {"node": "worker", "ok": False},
]
counter = {}
for t in traces:
    if not t["ok"]:
        counter[t["node"]] = counter.get(t["node"], 0) + 1
print(sorted(counter.items(), key=lambda x: x[1], reverse=True))
```

### 验收清单
- [ ] trace 字段完整
- [ ] 失败可归因到节点
- [ ] 有 Top3 失败统计

### 时间预算（2h/4h）
- 2h：基本追踪
- 4h：可视化失败统计（表格即可）

---

## Day7
### 今日目标
完成 Week3 整合：RAG + 记忆 + 评测 + 观测闭环。

### 先懂概念（通俗解释）
今天你要把“知识输入、任务执行、结果评价、失败修复”连成闭环，形成可迭代系统。

### 动手步骤（Step 1..N）
1. 跑 20 条评测任务，记录基线。
2. 改一处策略（比如检索 k 值），再跑。
3. 写结论：改动是否真的有效。

### 练习题
从失败样例里挑 3 条，分别给出“下一步修复动作”。

### 分步提示
1. 一次只改一个变量。  
2. 保留改动前后数据。  
3. 修复动作要可执行（不是空话）。

### 参考答案（可运行）
```python
before = {"success": 0.78, "avg_steps": 4.2}
after = {"success": 0.84, "avg_steps": 4.5}
print({"delta_success": after["success"] - before["success"]})
```

### 验收清单
- [ ] 有基线和对比数据
- [ ] 能指出改动收益与副作用
- [ ] 有下周项目化改造清单

### 时间预算（2h/4h）
- 2h：跑完一轮并写结论
- 4h：完成失败修复计划

---

## 周末复盘
- 哪个环节提升最大：检索、记忆、评测还是观测？
- 目前成功率卡在哪个区间？主要瓶颈是什么？
- Week4 项目封装前，你最想先稳住哪项指标？

## 常见错误
- 评测集太小或太同质，导致“假提升”
- 一次改太多变量，无法归因
- 只看成功率，不看失败类型和步数
- 记忆无限增长，反而污染上下文
