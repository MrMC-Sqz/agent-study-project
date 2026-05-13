> Legacy：本作业已迁移到 `homework.ipynb`，此处保留为文字备查版本。

# Week 1 作业：单 Agent 最小闭环

## 目标
完成一个可运行的单 Agent，具备：工具调用、最大步数、基础日志。

## 必做任务
1. 实现 `calculator` 工具（含参数校验）。
2. 跑通一次 function calling 回路。
3. 增加 `max_steps` 防空转。
4. 输出结构化结果：`status/steps/answer`。

## 提交物
- 可运行代码（建议放 `projects/final-project` 的 `src/` 内）
- 10 条测试任务结果
- 失败样例至少 2 条与原因

## 验收标准
- 任务成功率 >= 70%
- 工具参数错误可被识别并提示
- 超步数时不会卡死

## 加分项
- 增加 guard（敏感词拒绝）
- 增加简单指标统计（成功率、平均步数）
