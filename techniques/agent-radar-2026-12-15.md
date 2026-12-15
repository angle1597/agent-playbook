# Agent systems radar 2026-12-15 14:10 CST

Adoptable rules (sources in advanced-agent-systems.md §24):

1. Approval = one attempt, not one command class. Never cache approval by command text/call ID; a retry with wider permissions needs fresh approval. Wrappers (xargs/scripts/sub-shells) do not inherit inner-command allow rules. (Claude Code 2.1.347, OpenAI Agents SDK alpha.7, 2026-12-14)
2. Save money by in-task delegation, not pre-task routing: strong lead delegates routine subtasks mid-task to a cheap partner (same score, ~half cost in Perplexity's vendor test); distrust single-run look-ahead oracle routing claims (overstates gain ~2x; use cross-fit on fresh runs).
3. Rehearse writes in a private overlay over live reads (ToolVisor pattern, arXiv:2612.17637): speculative writes never land, reads merge session effects, commit = replay after approval. No mock worlds, no real writes before approval.
4. Redact/filter before streaming or persisting, never after (LangChain 1.7.0 PIIMiddleware fix).
