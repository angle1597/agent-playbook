# Delegation coverage and nested instructions (2026-12-27)

Sources: ProgramBench Pro arXiv:2612.33947 (2026-12-21, open-sourced 2026-12-23);
PoirotBench v1.0 (2026-12-26, poirotbench.com); Sourceplane AGENTS.md monorepo
measurement (2026-12-27, sourceplane.ai/blog/agents-md-monorepo).

## Rules

1. Subagents earn their cost when the bottleneck is behaviour-discovery and
   verification coverage on wide, parallelisable work — not by default.
   Measure with a delegation on/off toggle at fixed model and time budget
   (ProgramBench Pro: Sonnet 5.5 max 69.1 with subagents, 54.2 without;
   terminal TUI near-flat, so benefit is not uniform). Note delegation
   raises model usage; it is not an equal-token comparison.
2. An agent's self-test pass rate is not acceptance evidence (reported
   97.2% vs actual 46.0; 45.2% of all-green self-test runs scored <30
   hidden). Acceptance must check the never-probed list: 76.6% of sampled
   hidden failures were behaviour never explored (features x variants).
   Require a coverage table, not a pass rate.
3. Verify links, order, and relations — not only final state, object
   inventory, or counts. PoirotBench: 5 of 15 correct final cube states
   came from the wrong move sequence; object checks passed more than
   spatial-relation checks in every configuration.
4. Small benchmarks: run leave-one-task-out ranking sensitivity and flag
   category leads that depend on a single task. Label abstentions and
   timeouts separately from capability scores.
5. Nested instruction files (AGENTS.md) are concatenated, never adjudicated:
   root holds only rules true everywhere, package files hold only the
   difference, exceptions name the rule they replace. No tool loads every
   file at start; Codex CLI 0.180.0 does not add nested files after reading
   into a package, so the launch directory decides which rules an agent
   sees. State the working directory when delegating and read back which
   instruction files actually loaded. Rules that must hold go in CI or a
   deterministic check, not in an instruction file.
