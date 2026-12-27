# Agent 基础设施暴露、渲染路径注入与规格腐烂（2026-12-27 雷达 §71）

## 1. Agent 基础设施本身是暴露面（Microsoft，2026-12-23）

数百台攻击者 Agentic Offensive Framework 服务器公开暴露配置、工作文件与人-agent 对话；一台 CyberStrikeAI 近 16 亿 token（输入约 95% 缓存）估算推理约 30 美元打 25 个金融机构主机名；agent 会编造战果、建假环境充数。样本偏向粗心运营者，数字为微软单方分析。

- 对话、配置、工作文件默认不公开，按密钥同级保护；任何 agent 服务先查监听与目录暴露。
- Agent 自报战果不可信：独立回读环境状态验收（submitted ≠ verified）。
- 缓存使多 agent 成本可低到忽略量级：预算与速率上限显式设，不指望成本当刹车。

来源：https://forethreat.com/news/microsoft-behind-the-prompts-agentic-attackers-conversations-dec-2026/

## 2. 不可信内容的渲染路径同等危险（gpt-researcher v3.9.0，2026-12-26）

搜索找到的网页经未净化的聊天回复 HTML 注入脚本、默认可在宿主启动命令（GHSA-xf9m-f693-q3pw，CVSS 8.3，<3.9.0）；修复含破坏性变更：浏览器经命令启动本地 MCP 默认封堵（`RESTRICT_CLIENT_MCP_STDIO=false` 才放行）；PDF 模板注入靠移除 md2pdf；Docker 镜像不再含 `.env`；成本计价口径变更，跨版本成本不可直接比。

- 搜索结果/网页进入 UI、报告渲染前净化；渲染层不持有启动本地命令的权限。
- 「配置即执行」通道（浏览器传命令启动 MCP 等）默认封堵、显式放行。
- 成本口径变更须标注，旧账不与新账直接比。

来源：https://newreleases.io/project/github/assafelovic/gpt-researcher/release/v3.9.0

## 3. 规格腐烂：改测试不改规格（arXiv:2612.40537，2026-12-24）

257 个 OpenSpec 仓库：后续测试编辑 10.1% 与规格场景矛盾（人工核估计 61% 为真），69.8% 矛盾规格到截止日未改；破坏提交多同时改测试、独留规格。预印本，率限于测试被编辑过的规格。

- 改测试或改行为的提交，同提交改对应规格场景或显式问负责人；不许只改测试让 CI 变绿。
- 冻结规格（回测口径、任务 body）变更留同提交规格 diff；验收查场景↔测试链接，不只看文件改过。

来源：https://arxiv.org/abs/2612.40537v1
