# Evidence-consolidated shared memory; managed loop ≠ idempotent

Date: 2026-12-29. Sources: arXiv:2612.38711 (2026-12-23) + Harness Hub adversarial review (2026-12-25); AWS Bedrock Managed Agents for OpenAI preview (2026-12-28).

## Shared memory: consolidate against trajectories, never forward raw notes

- CoMATE ablation under one shared parallel protocol (ARC-AGI-3 public set, 6× GPT-5.5): no consolidation 55.1 RHAE; sharing agents' raw individual memories 51.0 (worse than baseline); plain summary 64.6; unstructured entries 72.8; evidence-grounded consolidation 80.1.
- Rule: a fresh-context consolidator checks each claim against the recorded trajectory before it enters collective memory. Every collective entry carries three fields: supporting evidence, epistemic status, applicability conditions. No evidence → not stored.
- Limits: preprint, public set only, main comparison not total-compute matched, no wall-clock/dollar cost. Treat the ordering (raw notes hurt) as the transferable signal, not the headline score.

## Managed agent loop: check idempotency and isolation before adopting

- AWS Bedrock Managed Agents for OpenAI (preview, 2026-12-28): AWS runs the Codex loop, session state and compaction; tools execute on customer compute; IAM SigV4 instead of API key. But create-session and send-message are non-idempotent (blind retry can repeat actions) and there is no user isolation beyond IAM.
- Rule: before wiring any hosted/managed agent loop, verify (1) which calls are idempotent and where the dedup key lives, (2) whether tenant isolation is real or only IAM/policy, (3) quota behaviour (429) and retry policy. Hosting the loop outsources plumbing, not correctness.
