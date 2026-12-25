# Still-valid requirements and benchmark validity

Date: 2026-12-26. Sources: arXiv:2612.41291 (2026-12-24), arXiv:2612.40707 (2026-12-24). Both preprints, not peer reviewed.

## Rule 1: regression set = still-valid requirements
Multi-turn tasks: every requirement carries state (active / revised / withdrawn) and the turn it took effect. Acceptance tests are generated from active requirements only.
- Testing only the final turn misses broken earlier features: 25 of 53 final-turn-perfect builds failed at least one earlier still-valid test (3DGameAgentBench, 65 games, 529 requests, 1,525 builds); adding earlier tests swapped the top two of 25 configurations.
- Re-running every old test unconditionally penalizes changes the user requested. State decides, not age.
- Selection/ranking conclusions must be re-checked on the still-valid set; final-turn green is not delivery evidence.

## Rule 2: validate the benchmark before trusting it
Self-built golden sets / evals need validity checks before use (BenchSage):
- Discrimination: if most models score >81%, ranking reliability is near zero; the set cannot rank.
- Split-half reliability and execution verification (claimed checks actually run).
- Design items for silent failures: stopping as soon as existing tests pass (edge cases and old functionality break), and conclusions contradicting the agent's own output.

## Scope
Applies to multi-turn coding/research tasks and any local eval used for model/harness selection. Does not replace equal-compute comparison or replay-forward acceptance; it feeds both.
