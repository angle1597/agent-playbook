# Facts-only blackboard: pass evidence, not conclusions (2026-12-12)

Source: Hugging Face, "Swarms, Solos, Messageboards, and Artifactory" (2026-12-11)
https://huggingface.co/blog/training-swarms-part-2
Equal generation budget (4,096 tokens/question); HiddenBench, clues split across agents.

- Free-form blackboard: 36.9% (beats vote only, Level 2 on the equal-budget ladder)
- Debate, 2 rounds: 68.8%
- Fact forwarding: 95.9% (~+31pp over token-matched pass@n, cost = 6.2 independent attempts)
- Shared context + forwarding: 97.2%; single agent with all facts, equal budget: 94.2%
- Same information for all agents (6 benchmarks, Qwen3.5-9B): debate / blackboard / coordinator all <= token-matched vote.

## Adopted rule

1. Split into multiple agents only when information is genuinely split; same-info teams earn nothing over voting.
2. Shared board is facts-only: agents may post evidence lines; posts containing a recommendation/verdict are rejected by the host, so a wrong lead cannot contaminate other contexts.
3. Judge any team on the equal-budget ladder: beat one attempt (L1), beat same-cost vote (L2), beat same-cost pass@n (L3). Below L3, fold back to a single agent.
