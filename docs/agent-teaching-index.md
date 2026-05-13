# Agent 教学手册导航（4周，按天7课）

更新时间：2026-05-13  
主线：开源优先（LangGraph / AutoGen / LlamaIndex）  
模型策略：云模型优先（OpenAI/Anthropic API），关键处提供本地替代（Ollama/HF）

## 使用方式
1. 先读 `agent-learning-roadmap.md` 了解全局目标。  
2. 再按周学习 `../lessons/week1.ipynb` 到 `../lessons/week4.ipynb`。  
3. 每天只做当天内容，不跳课。  
4. 每周 Day7 做整合与复盘，修完再进下一周。  
5. 每周作业提交以 `../assignments/weekX/homework.ipynb` 为准。

## 文件跳转
- Week 1 课程: [week1.ipynb](../lessons/week1.ipynb)
- Week 2 课程: [week2.ipynb](../lessons/week2.ipynb)
- Week 3 课程: [week3.ipynb](../lessons/week3.ipynb)
- Week 4 课程: [week4.ipynb](../lessons/week4.ipynb)
- Week 1 作业: [homework.ipynb](../assignments/week1/homework.ipynb)
- Week 2 作业: [homework.ipynb](../assignments/week2/homework.ipynb)
- Week 3 作业: [homework.ipynb](../assignments/week3/homework.ipynb)
- Week 4 作业: [homework.ipynb](../assignments/week4/homework.ipynb)
- 总纲: [agent-learning-roadmap.md](./agent-learning-roadmap.md)

## 先修关系（必须按顺序）
- Week 1 -> Week 2 -> Week 3 -> Week 4
- Week 2 依赖 Week 1 的工具调用和状态理解
- Week 3 依赖 Week 2 的编排与路由
- Week 4 依赖 Week 3 的评测与稳定性基线

## 每周目标速览
- Week 1：理解 Agent 基础，完成可运行单 Agent 闭环
- Week 2：掌握图编排与多 Agent 协作
- Week 3：补齐 RAG/记忆/评测/观测，提升可靠性
- Week 4：完成 MCP + 安全基线 + 端到端可演示项目

## 每日打卡表（28天）

| 周次 | Day1 | Day2 | Day3 | Day4 | Day5 | Day6 | Day7 |
|---|---|---|---|---|---|---|---|
| Week 1 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Week 2 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Week 3 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Week 4 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

## 学习节奏建议
- 工作日：按 2h 档完成当天“核心实践 + 验收清单”
- 周末：按 4h 档完成“整合练习 + 复盘记录”

## 产出物要求（到第4周末）
- 一个可演示 Agent 项目（多工具、状态管理、失败重试）
- 一份最小评测集（20条）
- 一份安全检查记录（提示注入/越权调用/敏感操作确认）
