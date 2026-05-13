# Agent 学习项目（4周实战版）

这个项目是你从零学习并实操 Agent 的完整工作区，适合直接上传到 Git 平台做版本管理与学习留档。

## 项目目标
- 4 周完成一个可演示 Agent 项目。
- 每周有课程、有作业、有验收标准。
- 全程保留学习轨迹，便于复盘与迭代。

## 目录结构

```text
agent-study-project/
├─ docs/                  # 路线图与导航
├─ lessons/               # 每周教学 Notebook（week1~week4.ipynb）
├─ assignments/           # 每周作业 Notebook + 历史 md
├─ projects/
│  └─ final-project/      # 终期项目说明与交付物
├─ scripts/               # 可选脚本（评测/统计/自动化）
└─ README.md
```

## 学习顺序
1. 先看 `docs/agent-teaching-index.md`
2. 再按顺序学习 `lessons/week1.ipynb` -> `lessons/week4.ipynb`
3. 每周完成 `assignments/weekX/homework.ipynb`
4. 最后完成 `projects/final-project/README.md` 规定的交付

## 兼容说明（Legacy）
- `lessons/*.md` 和 `assignments/week*/homework.md` 已保留为历史文字版备查。
- 日常学习与提交以 `.ipynb` 为主。

## 建议工作流（Git）
1. 每天学习前先 `git pull`（如果有远程仓库）
2. 每完成一个 Day 的作业就提交一次
3. 建议提交信息格式：`week1-day3: 完成工具调用循环`

## 环境建议
- Python 3.10+
- Windows PowerShell
- 云模型 API Key（OpenAI/Anthropic，二选一或并用）
- 可选本地替代：Ollama/Hugging Face

祝你 4 周之后不仅“会用 Agent”，还“会工程化地构建 Agent”。
