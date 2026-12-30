# 学到的技能可回滚、派发用稳定标识、拓扑排名跨任务验（2026-12-30）

来源：Qwen Code v0.35.0（2026-12-30 05:02 UTC，https://signal.tokenta.space/articles/qwen-code-v0-35-0-daemon-swarm-skill-rollback-december-30/ ）；OpenClaw v2026.12.24（2026-12-30 02:39 UTC，https://aicoder.com/news/news-20261230-openclaw-v2026-12-24-swarm-project-tool-search-rollback ）；TeamworkBench arXiv:2612.45869（2026-12-30 公布，https://www.connectedresearchers.top/guide/paper/arxiv%3A2612.45869 ）。

## 规则
1. agent 自己学/写的技能是待审查代码：安装须可审计、可回滚、带安全阻断，默认不直接进工作区生效；插件/技能安装前给可审查的 install card。
2. 派发目标用稳定项目标识（如 projectId）而非路径字符串（cwd）；接口换键时旧键显式拒绝、不静默猜测，升级前 grep 协调者自动化里的旧参数。升级回滚须保留会话与心跳/指令文件，升级前验证。
3. 不用单一任务给协作拓扑排名或选型：TeamworkBench 中 45 对范式比较有 36–44 对排名在任务间反转，同质量分成本可差近三倍。选型证据须跨任务类型报排名稳定性，质量与成本分开报。

限定：发布说明二手复述、未独立运行；TeamworkBench 为预印本、仅 Minecraft 建造、实测 6/50 任务。
