# Audit starvation, submitted != verified, error-path redaction (2026-12-27 radar)

Sources: Qwen Code v0.32.0 (2026-12-26); MCP reference servers v2.10.0 (2026-12-25, GHSA-wmqp-mjqx-wrvr); Audit Starvation arXiv:2612.41276 (2026-12-24); Scout-and-Probe arXiv:2612.39801 (2026-12-23). Preprints unreplicated where noted.

## Rules

1. **Submitted is not verified.** Multi-agent status/ledgers keep `submitted` and `verified/awaiting-verification` as separate states; a worker's submitted report never counts as a verification pass. (Qwen Code 0.32.0 Agent Team panel does this where the runtime exposes it.)
2. **Delegation must not widen permission.** Subagents inherit the parent run's permission mode and each of their tool calls is checked like the main agent's. Keys for untrusted-code review stay in a host-side proxy, never injected into the untrusted container.
3. **Redact error paths, not just normal returns.** Any tool that passes underlying command stderr to the model can leak credentials embedded in URLs/config on failure, even if its success output is redacted. Apply the same redaction to every tool/prompt error message.
4. **Verify the installed version after a security upgrade.** Exit code 0 does not prove the fixed version landed: a raised runtime floor (e.g. Python >=3.11) makes pip on the old runtime silently backtrack to the vulnerable release. Read back the actual version.
5. **Audit budgets starve whole violation types.** Spending a small human-audit budget only on the most-suspicious-scored actions caught vague-requirement violations at 1.9-7.5% under a 10% budget — below random auditing's 10% — while overall recall (0.20-0.22) looked fine. Report recall per violation type including the worst type, and reserve a random-audit share; aggregate recall is not coverage evidence.
6. **Label-free monitors carry a load-bearing assumption.** Scout-and-Probe (94% flagged, AUROC 0.996) assumes a representative normal calibration window and a normal majority per task; at 10% attack rate with 20 calibration tasks, recall fell to 65.1% and 18.8% of alarms were false. Test rare-attack false-alarm share before adopting, not AUROC alone.
