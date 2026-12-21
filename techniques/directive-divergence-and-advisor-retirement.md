# Directive divergence, selective convergence — and don't build on a host's advisor slot

Date: 2026-12-22 (agent-systems radar §50)

## Rule 1: parallel tracks diverge in isolation, converge only at checkpoints
Source: Polyphonic Agents, arXiv:2612.30761 (submitted 2026-12-18, announced 2026-12-21; preprint, author-reported numbers, no equal-token cost in abstract). Agent Stave evaluated single-agent search and multi-agent orchestration under identical settings: existing multi-agent methods did not consistently beat single-agent counterparts. Named failure modes: sharing progress without distinct search directions causes early convergence; pruning by intermediate score discards still-developing solutions.

Adopt:
- Assign each parallel track a mutually distinct direction and an isolated workspace; no mid-run progress sharing that pulls tracks to the same solution.
- Merge only at scheduled checkpoints, where each track decides to ignore, combine, or adopt other tracks' candidates (selective convergence).
- Do not prune a track on intermediate score alone.
- Before adding tracks, run a small-budget probe to test whether the task benefits from more tracks at all.

## Rule 2: a host's built-in advisor is not a foundation
Source: Claude Code /advisor deprecation (2.1.353 dialog 2026-12-18/19, docs 2026-12-20). Advisor turns off 2027-01-05 UTC (subscriptions/Console) and 2027-01-20 UTC (AWS/GCP managed); official guidance is to pick a single strong model instead. `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1` is a transition escape hatch with no end-date promise; the API-side advisor tool's fate was unstated.

Adopt:
- Do not design new workflows around a weak-executor + strong-advisor slot owned by the host; it can be switched off unilaterally with no successor.
- When a second opinion is needed, use a self-controlled fresh-context reviewer (separate session/subagent, verbatim evidence), not the host's advisor feature.
- Migrate existing advisorModel configs before the shutoff; treat the escape hatch as transition only.
