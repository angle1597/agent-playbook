# 批准疲劳与评审回归（2026-12-16 雷达采纳）

来源：Netflix Technology Blog 2026-12-14《Isolating, observing and controlling AI agents》https://netflixtechblog.medium.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7 ；Anthropic Claude Code /eval-builder 文档（2026-12-14 随 2.1.347 公开 beta）https://code.claude.com/docs/en/eval-builder

## 规则

1. 批准疲劳是机制问题：deny-by-default + learn mode + 频繁批准提示，会让批准变成无脑点击、allowlist 只增不减，安全与效率双输（Netflix 生产复盘）。本地做法：平台级默认 + 少量高信号拦截；批准/退出原因记账；不靠「多问几次」求安全。
2. 身份与凭证分离：agent 沙箱内不持有有效凭证，代理在沙箱外附唯一身份并记活动；策略可细到单个 HTTP method/path，必要时直接终止 agent。
3. 评审规则改动先回归：用历史失败集（引入 bug 后被修的案例 + 相似健康案例）测召回（已知问题抓到几成）与噪声（健康案例误报数）；约三分之一留出防对着评测集调规则；先同配置跑两遍看自然波动，集子太小不下结论。

适用：本地批准卡/allowlist 设计、红队与评审规则进 playbook 前的验收。不适用：把厂商自述当对照数字——Netflix 无对照组，/eval-builder 分数只对自家仓库历史有效。
