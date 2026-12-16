# Agent systems radar 2026-12-16 — adoptable rules

Sources dated 2026-12-14/15; full record in advanced-agent-systems.md §28.

1. **Small judgments go to decision models first.** Gemini Decision 2 (2026-12-15, $0.10/1M input, $0 output, 120–170 ms) and open Nemotron 3.5 Decision 8B (~18 ms local) price the routing/review/triage layer. Before dispatching a full subagent for a yes/no or pick-one call, ask whether a decision model can do it; self-test calibration before trusting its probabilities (no p95 published).
2. **Approval prompts will be turned off; guardrails live outside the agent.** Bloom Atlas (2026-12-14, 10k+ endpoints, vendor sample): ~1/5 sessions run with prompts off, 14% reach production. Platform defaults + sandbox + identity separation, few high-signal intercepts, log opt-outs. Never rely on the prompt layer alone.
3. **Auto-fix loops need an attempt cap and a billing owner.** GitHub Agent Merge (2026-12-15) auto-fixes review comments org-wide, billed to the PR author. Any review-fix loop: cap attempts, attribute cost, measure recall/noise before widening.
4. **Pin framework extensions by version + hash; protected commands are not overridable.** Google Agents CLI 1.18 (2026-12-15) ships experimental manifest v1alpha1 and recommends pinning + SHA-256; ADK Go 2.10.0 same day carried 10 breaking changes in a minor. Read breaking lists before upgrading any agent framework line.
