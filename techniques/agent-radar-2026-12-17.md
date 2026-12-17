# Agent radar 2026-12-17: full-trajectory eval, skill quality, approval channel, tracing defaults

Sources dated 2026-12-15/16 (one 2026-11-07 preprint surfaced late). Full detail: advanced-agent-systems.md §31.

## Adopt

1. **Evaluate every trajectory cheaply, escalate only flagged ones.** LangChain raven-1 (2026-12-16) is a dedicated trajectory model: up to 5M-token traces, multi-question structured answers with evidence spans, $1.14/1,000 trajectories in vendor benchmark (77.3 vs Opus 5.5 85.3 at $497). Vendor numbers, unreplicated — validate recall/noise on local historical failures before trusting. Pattern to copy regardless of vendor: cheap full-coverage trajectory eval + expensive model only on flagged runs.
   https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories

2. **Skill quality is measurable; bad skills are worse than none.** Controlled SOP study (arXiv:2611.12953, fixed model/tasks/tools, 8 arms, 13 SOPs): single agent 67.4%; high-quality skills 73.1% at 3.0x tokens; degraded skills 59.8% (below baseline); every coordinated arm 1.4-4.7x tokens, 2.6-5.8x latency; only full-context orchestrator with commit-with-basis + one re-dispatch + output validation significantly beat baseline (75.6%, 4.7x tokens). Score skills before admission, delete degraded ones, give workers full context not slices.
   https://arxiv.org/abs/2611.12953

3. **Voice/chat can instruct, never approve.** Claude Code voice beta (2026-12-15): spoken requests enter the session, but permission prompts, plan approvals and multiple-choice answers stay on screen; a spoken "yes" is not approval. Copy the guardrail for any voice/chat-triggered execution.
   https://claude.com/changelog/voice-conversations-in-claude-code

4. **Check tracing defaults before enabling observability.** Cloudflare Agents 0.37.0 (2026-12-16): PiHarness/piTracing record prompts, system instructions, tool definitions/arguments/results and errors by default; `content: false` keeps metadata only. Any full-trajectory eval/tracing pipeline: metadata by default, content recording explicit with retention.
