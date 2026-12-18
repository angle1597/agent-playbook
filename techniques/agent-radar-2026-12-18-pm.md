# Agent radar 2026-12-18 pm — adoptable rules

Sources: HF SmolSwarm 2026-12-17 https://huggingface.co/blog/smolswarm ; Anthropic long-session best practices 2026-12-16 (via https://cellcog.ai/blog/claude-code-best-practices-long-sessions/); ADK Python v1.40.0 2026-12-17/18 https://q-xuan.github.io/agent-horizon/2026/12/18/summary-en.html

1. Train/protocol the collaboration before adding agents: distill successful team trajectories (share approach early, verify by a different method, refuse polite agreement) into protocol/examples; accept only on equal-token comparison vs serial single agent. (SmolSwarm: 4 trained = 16 base at ~1/4.8 output tokens, math only, vendor-measured.)
2. Hard rules need a deterministic layer: irreversible/safety rules live in deny rules, hooks, or CI — an instruction-file "never" is still a request. Audit instruction files periodically: delete all-caps IMPORTANT/NEVER (newer models over-generalize) and stale wide allow rules (e.g. `git push *` also matches `--force`). Acceptance tests written first, protected from edits by the producer.
3. Tool egress defaults: SSRF guard (validate host/IP, pin resolved IP, block redirects, private-network opt-in only); config/session deserialization allowlist-only; shell allowlists match whole tokens, not prefixes; unknown proxy endpoint fails closed.
