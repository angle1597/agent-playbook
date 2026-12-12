# Long-run agents: budget hard-stop, per-agent identity, tune single first (2026-12-12)

Sources:
- OpenAI GPT-6.3 Astra Persistent mode (2026-12-11): single request runs hours, sometimes >1 day (Codex / Responses API); vendor numbers only; system card warns higher warning-skip tendency. https://www.beri.net/article/openai-gpt-6-3-astra-8-40-pricing-persistent-mode-native-audio-video-1m-context-272k-price-tier-vals-artificial-analysis-migration-checklist
- Anthropic Claude Tag GA + Workload Authorization Grant (2026-12-08): per-agent short-lived OAuth credential, scoped, revocable; IETF draft-carleton-workload-authz-grant. https://claude.com/changelog/claude-tag-in-slack-is-generally-available
- Meta MARS (arXiv:2612.15488, 2026-12-09): tuned single agent almost always more compute-efficient than a team; teams mainly buy wall-clock. https://arxiv.org/abs/2612.15488v1

## Adopted rules

1. Any long-run / persistent agent gets a hard stop before launch: per-task spend cap, checkpoint review (human or cheap model), stuck-loop detection. No unbounded max_turns / runtime.
2. Credentials are per-task/per-agent, short-lived, separately revocable; never one shared key for all resident tasks. Register owner, permission scope, audit log per resident task.
3. Before adding agents, tune the single agent's exploration/restart first; record separately whether a team buys compute efficiency or only wall-clock speed. Judge on the equal-budget ladder.
