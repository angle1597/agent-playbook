# Agreement-State Ledger, State-Machine Plan Gate, Team Cost Table (2027-01-02)

Sources: arXiv:2612.49497 (2026-12-30), arXiv:2612.49260 (2026-12-30), amux one-agent-beat-thirty (2027-01-01). Preprints / vendor self-test, not independently replicated. Full notes: advanced-agent-systems.md §97.

## Rules

1. **Termination is a ledger state, not a round count.** Multi-agent discussion ends when the shared agreement ledger (open / resolved issues) has no open items. Raw transcript does not protect settled points; they reopen as context grows. Reopening a resolved item requires an explicit reopen with new evidence.
2. **Protocol alone does not converge.** Process rules (critique-then-reflect) need a structured state the orchestrator reads directly; in the ablation, protocol-only failed to converge, protocol+ledger resolved 104/104 disagreements at ~77% fewer tokens vs unstructured baseline (small model, one domain).
3. **Compile repeated tool flows into a verifiable plan.** Model writes a finite state machine (one tool call per state, no mutable variables), a deterministic validator checks it before any tool runs, deterministic code executes. Reported: Claude model calls -39–45% with no completion loss; 14B monitoring 28/30 vs 16/30 stepwise.
4. **Valid is not correct.** The validator's blind spot is legal-but-wrong plans (7B failure mode). Plans still need task-level tests and human sign-off; never report validation pass as correctness.
5. **Strong-planner / weak-executor is a cost structure to prove, not assume.** Compare at equal cost (model, task set, call count, reasoning effort fixed) before adopting.
6. **Teams buy wall-clock, not quality.** Report team results in three columns together: score, cost, time. In the amux test (393 runs, $219 Haiku, vendor's own arrangement) a single agent won 8/8 pairs by ~31 points; the 30-agent team was faster at ~3x cost; arrangement vs no arrangement differed ~3 points (within noise).
7. **Orchestration must pass equal-cost comparison.** Standups/managers/reviews that do not beat no-arrangement outside noise do not get paid for.
8. **Parallel fixers have a conflict inflection.** 1→64 fixers cut time 28→16 min holding ~90%; at 128 budget burned on conflicting changes. Measure conflict rate before scaling parallelism.
