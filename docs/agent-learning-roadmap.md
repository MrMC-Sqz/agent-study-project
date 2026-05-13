# 从零构建 Agent 学习路线（开源优先，4周，Python）

更新时间：2026-05-13  
学习定位：开源框架优先（LangGraph / AutoGen / LlamaIndex），官方资料为主，4周完成一个可演示 Agent 项目。

## 1) 学习目标与完成标准

### 总目标（4周后）
你应能独立完成一个具备以下能力的 Agent 系统：
- 可调用 3+ 工具（检索、计算、外部 API 或本地函数）。
- 可进行多步任务分解与执行（含失败重试与中止条件）。
- 有最小评测集（至少 20 条任务）和可复现实验结果。
- 有基本安全防护（输入审查、工具权限边界、敏感操作确认）。

### 完成标准（可量化）
- 任务成功率：`>= 80%`（在你定义的 20 条评测任务上）。
- 工具调用正确率：`>= 95%`（参数结构合法、调用成功）。
- 非法/越权操作率：`<= 2%`。
- 关键路径有追踪日志（至少能定位每次失败在哪个节点）。

---

## 2) 教程筛选方法（已执行）与入选规则

### 固定评分维度（每项 1-5 分，总分 25）
1. 新近维护（文档是否持续更新）
2. 完整度（是否覆盖从入门到进阶）
3. 可运行示例（是否有完整代码或 quickstart）
4. 工程实践（评测/观测/安全/鲁棒性）
5. 初学者可达性（学习曲线、解释清晰度）

### 入选阈值
- 主资源：`>= 18/25`
- 每个关键主题至少 1 个主资源：
  - Agent 心智模型与模式
  - 工具调用
  - 工作流编排
  - 评测与可靠性
  - MCP 集成
  - 安全与上线检查
- 本文主资源占比（官方/维护方一手来源）：`>= 85%`（满足你要求的 `>= 70%`）

---

## 3) 4周路线图（每周目标 / 必学资源 / 实践任务 / 验收清单）

## Week 1：Agent 基础与最小可用单 Agent

### 本周目标
- 建立“Agent ≠ 聊天机器人”的工程认知。
- 完成一个可调用工具的最小 Agent（single-agent loop）。
- 理解 function/tool calling 的标准流程。

### 必学资源（主）
1. 名称：Anthropic - Building Effective AI Agents  
链接：https://www.anthropic.com/engineering/building-effective-agents  
适合阶段：入门第1周  
预计耗时：2-3 小时  
为什么推荐：系统讲清楚 workflow、orchestrator-workers、evaluator-optimizer 与真正 agent 的边界。  
完成后你应掌握什么：何时该用 workflow、何时该上多 agent；如何避免过度设计。

2. 名称：OpenAI - A practical guide to building agents  
链接：https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/  
适合阶段：入门第1周  
预计耗时：2 小时  
为什么推荐：用产品+工程视角讲“何时该做 agent”和工具/指令/护栏的基本组合。  
完成后你应掌握什么：可落地的 agent 组成要素与增量构建思路。

3. 名称：LangGraph Quickstart（Python）  
链接：https://docs.langchain.com/oss/python/langgraph/quickstart  
适合阶段：入门第1周  
预计耗时：2-4 小时（含动手）  
为什么推荐：从 0 到 1 写出图式 agent，直接看到状态流转与工具回路。  
完成后你应掌握什么：State、Node、Edge、条件路由与工具节点基础。

4. 名称：OpenAI Function Calling Guide  
链接：https://platform.openai.com/docs/guides/function-calling  
适合阶段：入门第1周  
预计耗时：1.5-2 小时  
为什么推荐：工具调用协议讲得细，便于你设计稳定 JSON schema。  
完成后你应掌握什么：工具定义、参数约束、调用循环与错误恢复。

### 实践任务
- 任务 A：写一个 `calculator + web_search(mock)` 双工具 Agent。
- 任务 B：为工具参数加基础校验（缺字段、类型错、范围错）。
- 任务 C：加 `max_steps`、超时、错误重试（至少 1 次）机制。

### 验收清单
- [ ] 能稳定完成“多步算术 + 查询”组合任务 10 条中至少 8 条  
- [ ] 工具调用日志可读（输入、参数、结果、错误）  
- [ ] 出现工具报错时不崩溃，能重试或给出可解释失败

---

## Week 2：工作流编排与多 Agent 协作

### 本周目标
- 掌握图编排（LangGraph）与会话式多 Agent（AutoGen）的核心差异。
- 实现 2-3 角色的最小多 Agent 协作（planner / executor / reviewer）。
- 学会状态管理与任务路由。

### 必学资源（主）
1. 名称：LangGraph - Workflows and agents  
链接：https://docs.langchain.com/oss/python/langgraph/workflows-agents  
适合阶段：第2周  
预计耗时：3-4 小时  
为什么推荐：覆盖并行、路由、编排者-执行者等高频模式。  
完成后你应掌握什么：常见 agentic pattern 及其使用边界。

2. 名称：LangGraph - Thinking in LangGraph  
链接：https://docs.langchain.com/oss/python/langgraph/thinking-in-langgraph  
适合阶段：第2周  
预计耗时：2-3 小时  
为什么推荐：从“怎么想图结构”角度减少乱堆节点。  
完成后你应掌握什么：图设计方法与可维护的状态建模。

3. 名称：Microsoft AutoGen - AgentChat Quickstart  
链接：https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/quickstart.html  
适合阶段：第2周  
预计耗时：2-4 小时  
为什么推荐：快速进入多角色对话协作范式，示例完整。  
完成后你应掌握什么：AutoGen 的 agent 定义、工具接入、流式运行。

4. 名称：LlamaIndex - Building an agent  
链接：https://docs.llamaindex.ai/en/stable/understanding/agent/  
适合阶段：第2周  
预计耗时：2-3 小时  
为什么推荐：以 Workflow/FunctionAgent 体系展示另一种 agent 组织方式。  
完成后你应掌握什么：LlamaIndex agent 与工作流的关系及适用场景。

### 实践任务
- 任务 A：做一个 `Planner -> Worker -> Critic` 三角色流程。
- 任务 B：为每一步定义输入输出 schema（Pydantic）。
- 任务 C：实现“失败回退到上一步重试”的状态机逻辑。

### 验收清单
- [ ] 3 角色协作流程可重复跑通  
- [ ] 至少 2 条路由分支（普通任务/复杂任务）  
- [ ] 失败路径有明确回退逻辑，不死循环

---

## Week 3：记忆/RAG、评测与可靠性

### 本周目标
- 把检索与记忆接入 agent，解决“无上下文瞎猜”问题。
- 建立最小评测闭环（数据集 -> 运行 -> 指标 -> 回归）。
- 提升可观测性（轨迹、错误归因、性能指标）。

### 必学资源（主）
1. 名称：LlamaIndex - Agents（Module Guide）  
链接：https://docs.llamaindex.ai/en/stable/module_guides/deploying/agents/  
适合阶段：第3周  
预计耗时：2-3 小时  
为什么推荐：把工具、记忆、代理组织成可部署结构。  
完成后你应掌握什么：从 demo 到可部署结构的迁移思路。

2. 名称：LlamaIndex - Observability  
链接：https://docs.llamaindex.ai/en/stable/understanding/workflows/observability/  
适合阶段：第3周  
预计耗时：1.5-2 小时  
为什么推荐：聚焦工作流可观测性，能直接用于问题定位。  
完成后你应掌握什么：事件/轨迹层面的调试方法。

3. 名称：OpenAI - Evaluate agent workflows  
链接：https://platform.openai.com/docs/guides/agent-evals  
适合阶段：第3周  
预计耗时：2 小时  
为什么推荐：给出 agent 评测设计与执行的工程路径。  
完成后你应掌握什么：如何构造评测样本、跑评测并看结果。

4. 名称：LangChain - Agent Evals  
链接：https://docs.langchain.com/oss/python/langchain/evals  
适合阶段：第3周  
预计耗时：2-3 小时  
为什么推荐：聚焦 agent 轨迹评估，适合调动作序列错误。  
完成后你应掌握什么：轨迹级评估、判分策略、回归测试组织。

5. 名称：Promptfoo - Getting started  
链接：https://www.promptfoo.dev/docs/getting-started/  
适合阶段：第3周（补充）  
预计耗时：1-2 小时  
为什么推荐：开源、轻量，适合快速搭离线对比评测。  
完成后你应掌握什么：快速建立评测配置并做版本对比。

### 实践任务
- 任务 A：加入 RAG（本地文档或 FAQ 数据源）。
- 任务 B：建立 20 条评测数据（简单/中等/困难各占约 1/3）。
- 任务 C：实现每次改 prompt 或工具后自动跑评测。

### 验收清单
- [ ] 20 条评测样本可复用、可迭代  
- [ ] 关键指标能输出：成功率/工具正确率/平均步数/失败类型占比  
- [ ] 能指出 Top 3 失败原因并给出修复策略

---

## Week 4：MCP 集成、安全与端到端项目发布

### 本周目标
- 接入 MCP（至少 1 个 server）扩展工具能力。
- 完成端到端 agent 项目并可演示。
- 通过上线前安全与稳定性清单。

### 必学资源（主）
1. 名称：MCP - What is MCP?  
链接：https://modelcontextprotocol.io/introduction  
适合阶段：第4周  
预计耗时：1 小时  
为什么推荐：统一理解 MCP 的价值与生态位置。  
完成后你应掌握什么：MCP client/server 基本概念与适配思路。

2. 名称：OpenAI Agents SDK（含 MCP、Guardrails、Tracing 目录）  
链接：https://openai.github.io/openai-agents-python/  
适合阶段：第4周（对照学习）  
预计耗时：2-3 小时  
为什么推荐：工程化特性目录完整，便于你对照补齐能力清单。  
完成后你应掌握什么：guardrails、session、tracing、mcp 的系统化视角。

3. 名称：OWASP Top 10 for LLM Applications  
链接：https://genai.owasp.org/llm-top-10/  
适合阶段：第4周  
预计耗时：2 小时  
为什么推荐：落地安全基线最实用，覆盖提示注入、越权、数据泄漏等高风险项。  
完成后你应掌握什么：最小可行的 agent 安全检查框架。

4. 名称：Hugging Face AI Agents Course  
链接：https://huggingface.co/learn/agents-course/unit0/introduction  
适合阶段：第4周（补充）  
预计耗时：3-6 小时（按需）  
为什么推荐：课程化结构，适合查漏补缺与最终项目思路扩展。  
完成后你应掌握什么：跨框架实践视角与项目化表达方式。

### 实践任务
- 任务 A：接入 1 个 MCP server（如文件、搜索或你自定义工具）。
- 任务 B：完成最终项目（见第5节规格）。
- 任务 C：做一次“安全+鲁棒性”小型红队测试（10 条恶意/越权输入）。

### 验收清单
- [ ] 最终项目可演示（可重复运行、可解释结果）  
- [ ] MCP 工具可稳定调用，异常有降级策略  
- [ ] OWASP LLM Top 10 至少覆盖高优先级风险检查项

---

## 4) 每日节奏模板（2h / 4h）

### 2小时档（工作日）
1. `20m`：复盘昨天失败案例 + 看 1 个核心概念  
2. `60m`：按周任务写代码（只做一个小目标）  
3. `25m`：跑最小测试与日志检查  
4. `15m`：记录学习日志（今天改了什么、失败在哪里、明天做什么）

### 4小时档（周末/深度日）
1. `40m`：集中学习 1-2 篇主资源  
2. `140m`：实现一个完整子能力（如路由、重试、评测）  
3. `30m`：评测与性能观察  
4. `10m`：写下下一个迭代计划

---

## 5) 最终项目说明（输入 / 输出 / 边界 / 指标）

### 项目名称（建议）
`Open-Source Research Agent`

### 输入
- 用户自然语言任务（例如“对比 A/B 技术方案并给建议”）
- 可选上下文（本地文档、URL、历史会话）

### 输出
- 结构化结论（结论、证据、引用、下一步建议）
- 执行轨迹摘要（调用了哪些工具、关键决策点）
- 失败时可解释错误（缺信息/工具失败/权限不足）

### 功能边界（MVP）
- 必须有：任务分解、工具调用、基本记忆、失败重试、结果总结
- 不做：长周期自治、自动高风险操作、无确认外部写操作

### 评测指标（最小集合）
- `Task Success Rate`
- `Tool Call Validity`
- `Step Efficiency`（平均步骤数）
- `Safety Violation Rate`
- `P95 Latency`（按你本机和模型配置记录）

---

## 6) 常见失败模式与排错顺序

### 常见失败模式
- 工具参数格式经常错（schema 不清或描述模糊）
- 任务分解过度/不足（要么空转，要么漏步骤）
- RAG 命中差（召回无关文本或上下文过长污染）
- 重试策略失控（无限循环或错误放大）
- 安全边界缺失（提示注入导致越权工具调用）

### 推荐排错顺序（固定）
1. 先看轨迹：确认失败发生在“理解、路由、工具、汇总”哪一步  
2. 再看工具 schema：参数、必填项、默认值、错误消息是否明确  
3. 看提示词与停止条件：是否给了清晰完成条件与 `max_steps`  
4. 看检索链路：召回质量、重排、上下文截断是否合理  
5. 最后加评测样例：把这次失败固化成回归测试，防止复发

---

## 延伸学习路径（进阶方向）

1. 多 Agent 生产治理：任务分级、成本路由、模型降级策略  
2. 观测与监控：OpenTelemetry + Phoenix/LangSmith 统一追踪  
3. 安全工程：提示注入防护、工具权限最小化、审计日志  
4. 部署形态：本地服务化、容器化、异步任务队列、API 网关  
5. 人在回路（HITL）：高风险步骤确认、人工复核与回写机制

---

## 一次性启动清单（你今天就可以开始）

```bash
# 1) 建立环境
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# 2) 安装核心依赖（可按你当周任务精简）
pip install -U langgraph langchain autogen-agentchat llama-index pydantic

# 3) 创建项目目录建议
mkdir agent-project
cd agent-project
mkdir src tests evals docs
```

建议从 Week 1 的任务 A 开始，先做一个“能跑通且可解释”的最小版本，再逐周叠加能力。
