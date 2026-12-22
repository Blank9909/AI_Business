# W1 数据分析 Agent 学习仓库

- 我是谁：物流公司大数据开发，正在向 AI 应用工程师扩展。
- 我要学什么：阿里云百炼 Managed Agents 快速开始 + 官方数据分析 Agent 教程。
- 本周产出：跑通一个数据分析 Agent；1 张会话截图；1 页操作笔记。

## 目录

- [官方系统提示词](agent_system_prompt.txt)
- [官方样例数据 orders.txt](orders.txt)（26 行，故意带 3 类脏数据和 1 个极端值）
- [W1 打卡记录](learning-log.md)
- evidence/：放会话截图

## W1 验收结论（2026-12-22）

- 通过：官方参考答案逐项一致——清洗后 25 行，总营收 45,560；East 37,590 > North 4,400 > South 3,570；Electronics 38,700 > Home 3,900 > Apparel 2,960；最大单笔 1025 = 24,000，占 52.68%。
- 产物：`/mnt/session/outputs/orders_clean.csv`、`/mnt/session/outputs/findings.md`（mark_artifacts 已登记）。
- 证据：`evidence/w1-session.png`。
- 额外做对：原始 amount 求和 46,720（高估 1,160），来自重复 1014 多计 1,800 与两个空值少计 640；1025 内部自洽，保留并给了剔除后的对照口径。
