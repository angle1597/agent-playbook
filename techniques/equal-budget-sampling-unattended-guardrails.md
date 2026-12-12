# Equal-budget first: sampling beats coordination; unattended write blacklist (2026-12-12)

Sources:
- Sampling or Coordination? (arXiv:2612.15580, submitted 2026-11-25, cross-announced 2026-12-11): small models, equal total-token budget, debate / generator-evaluator / planner-executor never detectably beat best self-consistency or single call on GSM8K/MATH/MMLU/MMLU-Pro/HumanEval; debate used 3.1x tokens of cheapest equally-accurate SC on GSM8K/MATH; hardest MATH levels 4-5 every workflow 5-8 points below equal-cost SC. https://arxiv.org/abs/2612.15580v1
- Hermes Agent v1.0.0 (Nous Research, 2026-12-08): subagents resumable after crash, but 250-step cap removed (no default ceiling); unattended turns refuse merges/releases/GitHub API writes/pushes to main. https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0
- Google AI Ultra third-party coding-agent pilot (2026-12-09 to 2027-01-09): subscription allowance portable into Amp/fx/Hermes/omp/OpenClaw/OpenCode/Pi, inference-only. https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/
- OpenAI API shutdown 2026-12-11: gpt-5/-mini/-nano/-pro, o3, o3-pro + snapshots retired. https://developers.openai.com/api/docs/deprecations

## Adopted rules

1. Same information, same model: spend budget on sampling + majority vote before debate/coordination. Any coordination workflow must pass an equal-cost dominance test (beat self-consistency at equal total-token cost) before adoption.
2. Unattended/scheduled agent turns get a write blacklist by default (no merge, release, repo API writes, push to main) unless explicitly authorized per task.
3. Subagents always carry an explicit step/budget cap; never rely on a framework default ceiling (it may be removed in a release).
4. Model IDs are configuration, not constants; check provider deprecation tables on a schedule.
