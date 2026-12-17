# Agent radar 2026-12-18: scoped memory writes + conclusion-support check

Sources (dated): Graphiti 1.0.0, 2026-12-16 GitHub release / 2026-12-17 Zep blog
(https://www.getzep.com/blog/graphiti-release-announcement/); StatValidBench,
arXiv:2612.26972, submitted 2026-12-16 (https://arxiv.org/abs/2612.26972v1);
Claude Projects default-on for Team, 2026-12-17, Anthropic help center via
https://jazz.security/dlp-explained/dlp-basics/claude-projects-on-by-default-team-plan-keep-disabled/

## Adopted rules

1. **Memory writes carry a scope key, or they are rejected.** Graphiti 1.0 made
   `group_id` mandatory on ingestion and UUID read/update/delete. Apply the same
   to any shared agent memory: unscoped writes fail closed, so one team's facts
   cannot pollute another's. Facts expire (validity window), never silently
   deleted — old conclusions stay, marked superseded.
2. **Verify the evidence-to-conclusion link before finalizing analysis.**
   StatValidBench (6 models, 432 paired tasks): generic agent conclusions were
   supported 74.1% of the time; adding target reconstruction + decision-evidence
   record + pre-finalization support check raised it to 85.4% (+11.3pp).
   "The workflow ran" is not acceptance; "the conclusion follows from the
   recorded evidence under the stated conditions" is.
3. **Model-written shared memory needs review + expiry.** Claude Projects
   (default-on for Team 2026-12-17) starts every cloud thread from model-written
   project memory. A fact mentioned once propagates everywhere. Memory writes
   should be reviewable and expirable, not auto-trusted.

Not adopted: installing Graphiti 1.0 now (PyPI still served 0.32.1 at the
2026-12-17 check — verify channel/version match before any upgrade).
