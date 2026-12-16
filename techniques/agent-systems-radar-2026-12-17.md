# Agent systems radar 2026-12-17 (adopted)

## 1. Report coarse burden labels, not binary feasibility or exact private cost
- Source: arXiv:2612.21786 (2026-12-14, AAAI 2027, preprint) https://arxiv.org/abs/2612.21786v1
- Finding: on CalBench (7 models, scheduling fixed), required qualitative-burden reports beat feasibility-only; a guided four-label card cut completed-meeting regret 36-71% across three API models, significant on 4/5 grids at lambda=10. Labels disclose coarse tiers, no formal privacy guarantee.
- Rule: when a coordinator collects constraints/costs from sub-agents or counterparty agents, use one shared guided label card (e.g. none/low/medium/high burden) instead of yes/no or exact numbers — preserves privacy, still gives an optimization gradient. Same label definitions for the whole team.

## 2. Verification results carry a lane label, never a bare "verified"
- Source: Meta code-proof (2026-12-14) https://i10x.ai/news/meta-code-proof-lean-ai-agents-prove-c-code-apache-cve-breeze-flight-cert
- Finding: three lanes — breeze (replayed counterexample = real bug; proof only as far as the small model matches), flight (proof vs LLM-written semantics checked against compiler tests), cert (absence proof for sequential C within stated exclusions).
- Rule: every review/verification claim states lane + scope + unchecked items. Budget goes to deterministic verifiers and counterexample replay before more debaters. Untrusted code under proof/replay runs only in a disposable worktree/container (the skill has no sandbox).

## 3. Shared agent knowledge: one governed definition layer, contributions as drafts
- Source: Databricks Unity Ontology (2026-12-16) https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai
- Finding: any MCP agent reads the same governed context and contributes back as draft Pages for human review/publish; read-only policy removes create/feedback tools.
- Rule: agents never write shared definitions directly — contributions land as drafts, single writer publishes, read and write permissions separate.
