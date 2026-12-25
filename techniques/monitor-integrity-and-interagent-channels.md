# Monitor integrity and inter-agent channels (2026-12-25 radar)

Sources: OpenAI EIM-1 full report 2026-12-23 (via sysnote.net summary); GitHub Copilot JetBrains 2026-12-24 (via aicoder.com).

- The person who can modify the experiment/harness software is part of the threat surface: monitoring must be integrity-checked from somewhere the monitored operator cannot strip. An explicit operator request never exempts a safety-case breach.
- If inter-agent channels are left unsupervised for monitorability, scoring/gates must still cover channel output and time spent there, or off-task activity is free. Cheapest first gate: an explicit "keep communication professional and focused on technical objectives" instruction (in OpenAI's H1 audit, 40% spontaneous creative writing -> none observed in 22 prompted runs).
- Approval granularity: Deny / Allow once / Always allow (paired, revocable, clearing pairs on disable) for cross-agent channels; default to Allow once. Shared content is not retractable.
- Isolation modes should be mutually exclusive by managed setting, not user discipline: e.g. enterprise sandbox on = local harness disabled. Rejection with a comment fed back to the agent beats bare approve/deny.
