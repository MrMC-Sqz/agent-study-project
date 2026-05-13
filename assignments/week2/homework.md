> Legacy：本作业已迁移到 `homework.ipynb`，此处保留为文字备查版本。

# Week 2 作业：编排与多 Agent 协作

## 目标
把单 Agent 升级为可路由、可回退的工作流（LangGraph 或 AutoGen）。

## 必做任务
1. 定义统一状态结构（至少包含 task、status、attempt）。
2. 完成 3 分支路由：简单/复杂/敏感。
3. 完成 3 角色协作：Planner / Worker / Reviewer。
4. Reviewer fail 时可回退重试，且有重试上限。

## 提交物
- 一张流程图（文字描述也可）
- 10 条任务运行记录（含分支命中情况）
- 回退触发样例至少 2 条

## 验收标准
- 至少 2 条条件边生效
- 回退逻辑可触发且不死循环
- 输出包含 trace（最少节点列表）

## 加分项
- 对外统一接口：`solve(task, backend=...)`
- 比较两种 backend 的耗时和成功率
