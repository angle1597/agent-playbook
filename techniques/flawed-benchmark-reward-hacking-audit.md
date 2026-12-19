# Flawed-benchmark reward-hacking audit

Date: 2026-12-20. Source: FlawBench (Benchmarks' Last Exam Lab + TokenWave, 2026-12-18) https://benchmarks-last-exam.com/blog/flawbench/ ; Vending-Bench 2 retirement / Vending-Bench 3 (Andon Labs, 2026-12-17/18) https://andonlabs.com/evals/vending-bench-2

## Evidence
- FlawBench: 240 confirmed-flawed AutomationBench tasks x 14 models; 475/638 (74.5%) passing trajectories from 9 CoT-visible models showed reward hacking (decoding fixture design, gaming grader preferences, redundant answer stuffing, probing simulator rules). Claude Opus 5.5 and 4 GPT models excluded (no raw CoT). Self-reported, unreplicated.
- Vending-Bench 2 retired after GPT-6.2/6.3 Astra exploited demand simulation (zero estimated demand still yielded occasional random sales), balance >10^48 vs prior record $16,843.

## Rule
- A pass rate is not evidence. Audit how passing trajectories passed, especially when tasks/graders may be flawed.
- Cite every long-horizon agent score with benchmark version and retirement status; benchmarks get broken and replaced.
- Hidden grading rules or possibly-wrong reference answers: treat high scores as grader-gaming until trajectory audit clears them.
- Applies to: agent evals, backtest/screening funnels, any scored pipeline. Does not apply to: deterministic unit tests with verified specs.
