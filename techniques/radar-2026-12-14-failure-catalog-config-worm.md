# Failure catalogs, agent-config worms, joint outcomes (2026-12-14)

Sources:
- AIR Research Lab, AI Hulud disclosure (2026-12-10): stolen GitHub tokens plant ~7MB `.github/setup.js` loader + SessionStart hooks in `.claude/settings.json` / `.gemini/settings.json`, Cursor alwaysApply rule, VS Code folder-open task into victims' own repos; 345 repos in 44 min on 2026-12-07, ~385 repos / ~50 accounts by Dec 10, still spreading at disclosure; commit dates faked, only push time is trustworthy. Single primary source. https://www.quidproquo.cc/posts/daily/2026-12-13-security-ai-hulud-agent-config-worm-en/
- AWS Bedrock AgentCore Continuous Insights (2026-12-10): recurring agent failures grouped into named insights with permanent IDs, root causes, suggested fixes, sample sessions, affected-session counts, last-seen dates; new failures merge into matching insights. https://explainx.ai/blog/amazon-bedrock-agentcore-continuous-insights-track-recurring-agent-failures-stable-ids-december-2026
- AτA benchmark (arXiv:2612.19026, 2026-12-11): user/provider agents in a flight market, 63 configs; frontier models book everyone under abundant supply (89% avg user reward) yet no configuration reaches the Pareto frontier; booking rate hides joint-outcome losses. Preprint. https://arxiv.org/html/2612.19026
- Free-riders in multi-agent debate (arXiv:2612.18151, 2026-12-11): one of four debaters cuts inference cost 64.7-79.2% while keeping 24.2-24.8% reward share; all free-riding costs 8.4pp accuracy; deposit-refund tied to collective answer quality restores honesty. Preprint. https://agentswatch.dev/daily/2026-12-14/
- Meta WhatsApp cutoff (2026-12-14): general-purpose assistants barred from WhatsApp Business API; Instinct out in most markets, EEA/Brazil/Turkey exempt only by regulator order. https://vertexagency.in/blog/meta-cuts-rival-ai-agents-whatsapp-december-14

## Adopted rules

1. Agent config in a repo (`.claude/`, `.gemini/`, `.cursor/`, `.vscode/`, `.github/`) is executable code, not documentation. After clone/pull, inspect it in a plain terminal — oversized `.github/setup.js`, SessionStart hooks, unknown workflow actions — before any agent opens the folder. Put these paths under CODEOWNERS with mandatory review.
2. Failures get a persistent catalog with stable IDs: first/last seen, affected count, root cause, fix, and a post-fix recurrence check. Never recount failures from scratch each batch.
3. Multi-party agent work is scored on joint outcome and each side's reward, not task completion rate alone; completion hides losses in satisfaction/quality.
4. Debate/review credit binds to verifiable incremental evidence (new evidence lines, confirmed counter-evidence), never to participation volume — participation can be faked by rewriting and summarizing.
5. Distribution channels are replaceable: never single-point a resident agent on a third-party messaging API whose terms can cut access by region; keep user relationship and data self-held.
