# Skill retirement and error localization (2026-12-25 radar §62)

Sources: arXiv:2612.38463 (2026-12-23), arXiv:2612.38007 (2026-12-22), Ling-Harness release coverage (2026-12-24). Preprints / secondary coverage, not independently replicated.

## Skill retirement (Skill Lock-In / PAWL)
- Success counts cannot retire harmful skills: optimistic judge feedback weakens measured effect without flipping its sign, sparse use dilutes it, routing changes starve unresolved skills of observations.
- Use separate admission and retirement gates. Zero is the retirement decision boundary; a permissive admission rule amplifies true harm.
- Randomly withhold a skill on tasks where it would be used to maintain task-matched no-skill references; govern admission/retirement with anytime-valid confidence bounds. In the matched setting PAWL retired 16/18 planted harmful skills vs 2/18 for success-count; admitted 15/18 helpful and 0/18 harmful synthesized coding skills. Planted harms; no held-out accuracy proof.
- A skill that stops being routed to is unresolved, not proven good. Mark it, do not silently keep it.

## Error localization (Where Does the Error Live?)
- Classify multi-agent failures before fixing: Attention (evidence present, not connected; 68% of misaligned in a 70-agent production workflow), Reach (23%), Plumbing (9%), Knowledge (1%). Fix Attention with synthesis/citation discipline, not more knowledge or more agents.
- Report the evaluator's own agreement (kappa fell 0.631 -> 0.507 -> 0.431 as questions got finer; step agreement 24%). Trust class ranking, not exact shares.
- For pre-action safety verification, extract facts deterministically: LLM extraction swung ±0.10 F1 across draws; a deterministic classifier held ±0.005.

## Long-run harness (Ling-Harness, MIT, 2026-12-24)
- Faithful compaction: anchor the task statement, preserve verbatim sections inside summaries, retain both ends of tool output, tie compaction threshold to output budget.
- Degenerate output: sanitize, deterministically rebuild literal tool-call frames, retry, grade partial recovery; block identical repeats, breaker can end the run.
- Optional verification in an independent read-only context, conclusions limited to mechanically checkable claims.
- Caveat: no built-in permission layer; it inherits the launcher's full access. Supply container/sandbox isolation yourself.
