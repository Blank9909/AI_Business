# Learning Log

## W1｜2026-12-22
- 本周看完：Managed Agents 快速开始 + 官方《搭一个数据分析 Agent》（控制台四步全流程）
- 本周交付：1 个可运行 Agent（w1-data-analyst）；1 条成功会话截图（evidence/w1-session.png）；orders_clean.csv（25 行）；findings.md
- 学会了：控制台四步（智能体→云端环境→会话→预览调试）；Agent 会用 bash 在 /mnt/session 沙箱里找文件、跑 python3、写 /mnt/session/outputs 并用 mark_artifacts 登记；清洗=去重 1014 + 按 unit_price×quantity 补 amount 1006/1019 + 规范 region 写法 + 保留 1025 极端值；清洗后 25 行/总营收 45,560
- 还不会 / 卡点：还没自己用 API/SSE 调；评测集、语义层与生产级权限还没做（后续周解决）
- 下周删掉（不做）：不重复建环境；不囤课；不考新证书；不碰模型训练
