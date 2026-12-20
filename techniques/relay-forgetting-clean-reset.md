# Relay Forgetting: Clean Reset Beats Long Context (2026-12-20)

Source: Paradigm, "Do AI Agent Swarms Work? Swarm Scaling Laws" (2026-12-18) + open-source nanoclimb harness; $75,000+ experiments, up to 128 agents, mostly Claude Opus 5.5 on the Anthropic Take-Home automated-research challenge. Secondary summaries: explainx.ai and yanhua.ai (2026-12-19). One benchmark family (+ second Rust task), author-reported, some swarm comparisons not significant (p=0.31-0.46). Treat as mechanism hypothesis with strong paired evidence, not universal law.

## Findings
- Lock-in: 1,027 continuous single-agent transcripts produced 0 major architectural breakthroughs after the first $20 of spend, despite $6,490 spent past that point.
- Carrying prose summaries / ledgers / sweep scripts across resets collapsed breakthrough rate 27.8% -> 0.0%.
- Relay: agent runs until a reviewing LLM judges it stuck, then context + workspace are wiped; next agent inherits only the best verified artifact, not beliefs/notes/tools. Clean verified-code-only handoff won 14/14 prospective paired trials (two models, two tasks).
- $400 four-agent nanoclimb beat a $3,481 128-agent communicating swarm; swarms did best when agents could not talk, sharing only the best verified artifact.
- Easy targets: reset overhead dominates, solo agent is fine. Relay pays when the problem is hard enough to stall.

## Rule for our work
1. When a long task stalls (no new verified output), do a clean relay: fresh context, pass only the best verified artifact (code/file/score + how it was verified). Do NOT pass prose beliefs, old workspace, or sweep scripts.
2. Stall detection by qualitative reviewer / no-progress governor, not fixed round count.
3. Multi-agent shared surface = current best verified artifact only; no free chat channel by default.
4. Before scaling agent count, test relay-of-1 vs swarm at equal budget; count trials and cost.
