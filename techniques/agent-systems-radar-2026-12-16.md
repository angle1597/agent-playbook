# Agent systems radar 2026-12-16 (adopted)

## 1. Dedupe evidence before voting/debate (echo effect)
- Source: arXiv:2612.24280 (2026-12-15, preprint) https://arxiv.org/abs/2612.24280v1
- Finding: shared facts repeated by many agents gain weight; 17-agent accuracy fell to 10.2% on HiddenBench. An 8-byte fact-fingerprint back-channel (relay only what a recipient lacks) raised Gemma 30.0%->93.8% with fewer tokens.
- Rule: coordinator dedupes evidence by source/fact before aggregation — N citations of one fact count once; unique evidence flagged separately; dispatch broadcasts held-evidence fingerprints, workers return only increments.

## 2. Every install line in a skill/plugin/MCP config is a supply-chain entry
- Source: AIR Security Finders Keepers (2026-12-15) https://i10x.ai/news/ai-agent-skills-784-npm-names-taken-over-finders-keepers
- Finding: 784 dangling npm names in agent instructions across ~2,000 repos now owned by others (760 security-placeholder, 24 anonymous runnable).
- Rule: before any agent-run install, verify package owner, age, versions, source repo; pin version+hash; unverified package names never auto-execute. Audit local skill configs for dangling names.
