# Team scaling buys speed, shared state breaks isolated scores (2026-12-15)

Sources:
- Anthropic Institute, Evidence from scaling agents (2026-12-15): 14 controlled tests at equal total agent-hours, 100-agent teams used ~1.14x output tokens of 10-agent teams and reached 95% of final score ~10x faster; team scaling factor 0.38-0.91; smaller teams eventually match. Internal: ~43,000 concurrent agents Oct 2026, >=10-agent teams 1% (Mar) -> 72% (Oct); one team asked permission 61,435 times in a day and added 11 agents for paperwork. Vendor self-report. https://www.unite.ai/anthropic-finds-larger-claude-agent-teams-speed-up-research/
- CloudGym (arXiv:2612.19067, 2026-12-15): 102 live shared-AWS cases; Opus 5.5 97.1% isolated -> 34.3% shared. Preprint; only 2 trials/condition, LLM-generated cases/oracles per ICLR 2027 reviews. https://aitrove.cloud/en/articles/cloudgym-can-ai-agents-manage-shared-cloud-infrastructure
- WaOps at WhatsApp (arXiv:2612.21445, 2026-12-14): exact root cause 41%, 65% incl. directional, misled 4%; consulted alerts cleared 32% sooner at median (observational). https://thegistofit.app/paper/2612.21445v1

## Adopted rules

1. Before expanding a team, state whether you are buying wall-clock or quality. Large parallel teams buy speed at near-equal compute only when subtasks are truly independent and no shared resource bottlenecks; quality claims still need equal-budget comparison. Sequential/shared-state work stays folded by default.
2. Count permission/approval round-trips in the ledger. Paperwork agents appearing is a fold signal, not a staffing need.
3. Any multi-agent/multi-user shared state (repo, cloud, budget, calendar) is evaluated under shared conditions; isolated benchmark scores are void for that deployment.
4. Production agents report exact / directionally-correct / misleading as three separate rates, with the misleading rate gated separately; versioned skills, first-response latency, and adoption rate logged together.
