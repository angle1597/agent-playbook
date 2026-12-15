# 常驻 agent 四规则（2026-12-15 雷达 §23）

1. **身份随发送者，agent 无自有权限**：多人共用 agent 每轮借发送者身份运行，凭证不进沙箱、不进 trace；工具按发送者权限校验。源：LangChain LangSmith Chat 重建 2026-12-14。https://newruntime.com/posts/how-we-rebuilt-langsmith-chat-into-a-persistent-30e147/
2. **问 / 等 / 通知单独验收**：信息不在上下文先问人、不猜；等回复不擅自推进；改动后通知受影响者。Cooperation Bench 75 题最佳可靠 38.7%，不问是 69/75 题最常见失败。源：arXiv:2612.15271（2026-12-09，预印本）。https://arxiv.org/abs/2612.15271
3. **预算调用前拦截**：每用户/agent/会话配额在每次模型调用前查，超限干净停并说明触发哪条；不靠滞后账单告警。源：AWS Agent Tokenomics 2026-12-07/08。https://www.infoq.com/news/2026/12/aws-tokenomics-agent/
4. **批准是带账本的卡片**：钱/安全/生产/删除/单向变更在一屏看全评审+暂存结果、签名留痕，其余自动流转；批准账本与任务账本一等数据。源：Browser Use Open Factory 2026-12-14（MIT，内部 81% 未审计，只采形态）。https://github.com/browser-use/factory

另记：路由省不省钱看原基线（Claude Auto 自报成本中性，2026-12-14）；模型别名静默换版（deepseek-flash 12-14）触发回归、生产钉版本；ADK Java 2.0 仅二手报道、官网文档仍标 v1.13.0，核实前不用。
