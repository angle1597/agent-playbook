# Deterministic swarm limits: check before every step, park at 100%, only a human raises the cap

Source: Capy Swarms / Captain Goals (Capy, 2026-12-17; 0.13.0 on 2026-12-18), https://capy.ai/blog/introducing-capy-swarms and https://capy.ai/changelog/0.13.0. Vendor-reported scale (104,397 agent runs, 8,121 cloud VMs, 117.9B tokens over a three-week security sweep of 325 repos) is not independently replicated; the mechanism below is what transfers, not the numbers. Capy also reports a five-hour burst that cost over $18,000 for two viable bugs — the limits shipped after that lesson.

## The rule

A multi-agent fleet's budget gate lives in the runtime, not in a prompt and not in an after-the-fact report:

1. **Approve caps before launch.** Spend, concurrent memory/compute, and allowed models are proposed with the plan and signed off before any worker starts. On large or untested sweeps, probe a small slice first, then scale.
2. **Check at the step boundary.** Spend is checked before every step; no new step starts once the cap is fully used. Memory is checked on every worker start; the model allowlist on every dispatch.
3. **Park, don't drift.** At the cap the fleet parks and sends one request to the human. Only a person can raise a limit; the coordinator cannot renegotiate its own budget.
4. **Coalesce wakeups.** When many workers finish at once, wake the coordinator once for the burst (Capy measured 15 completions -> 1 wake), so notification traffic does not drown the coordinator's context.
5. **Verify independently.** Verifiers run in a fresh environment on a second model family; workers claim tasks atomically (issue board) and hand off through shared files, not a group chat (O(N^2) message traffic).

## How it composes with earlier rules

- Loop budgets (token + money + wall-clock, checked in middleware) bound the total; a no-progress governor bounds wasted motion; this rule bounds *when* the check happens (before the next step starts) and *who* can lift it (only a human).
- Attention budgets for persistent agents (at most one unsolicited offer per 24h, seven-day wait after an ignored offer, default to silence when the history is unreadable — LangChain, 2026-12-19, https://www.langchain.com/blog/patterns-for-building-persistent-agents) are the same shape applied to user attention instead of money.

## Acceptance check

Before running any fleet: name the three caps, the check points, the park behaviour, and the single escalation message. If any cap is enforced only by instruction text, it is not enforced.
