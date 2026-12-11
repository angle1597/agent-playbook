# Agent systems radar 2026-12-11 20:10 CST

Adoptable mechanisms (sourced, dated; full log in advanced-agent-systems.md §10):

1. **Agent as registered identity** — Google team minis (2026-12-09, preview): verified corporate identity, dedicated address, named human owner, registry tracking, least-privilege, human approval before sensitive actions. Local copy: every persistent cron/agent task registers owner, permission scope, audit log.
2. **Durable thread + mid-run steering** — LangSmith Managed Agents (2026-12-09, beta per docs): pause for human approval for days without losing state; redirect a running agent instead of kill-and-restart. Local copy: state files + correction queue already approximate this; steering = send follow-up to running subagent rather than respawn.
3. **Same-model overseer ≈ chance** — Collusion Is a Game (arXiv:2612.16607, 2026-12-10): same-model text monitor balanced accuracy 0.512, behavioral detector 0.721; compliance instructions suppress talk, not behavior. Local copy: red team / supervisor should be heterogeneous or check behavior/artifacts, not same-model text review.
4. **Default-on agents need governance switches** — Claude Duet out of research preview 2026-12-10, Team default-on Dec 17; paired with Managed Agents pause/permission policies/audit (§9.4). Pause + audit are not optional once agents run unasked.

Sources: https://claude.com/resources/articles/claude-duet-waitlist-lifted ; https://www.langchain.com/blog/langsmith-managed-agents ; https://www.sanctity.ai/signal/google-gemini-agent-rival-models-e144 ; https://evovx.org/news/2026/12-11/collusion-is-a-game-llm-agent-cartels-on-day-one-without-being-asked/
