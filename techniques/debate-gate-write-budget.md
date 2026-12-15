# Debate gate + agent write budget (2026-12-16)

Sources:
- Consensus Without Verification (arXiv:2612.20577, submitted 2026-12-13, announced 2026-12-15): 6 datasets x 7 model families; reasoning models generally beat initial majority vote after debate, instruction-tuned models often worse; selective guidelines (verifiable models only, no strong initial consensus, early stop) keep gains, cut inference tokens 65.70% vs standard debate. Preprint. https://mlsanity.com/paper/2612.20577/
- AJuG (arXiv:2612.19414, announced 2026-12-15): debate +/- solver verification zero measurable gain over single call (ceiling); solver-verified constraint repair fixed 60/60 infeasible, zero wrong proposals accepted. Preprint. https://mlsanity.com/paper/2612.19414/
- Antigravity CLI agy 1.5.31 (2026-12-15): background task log full-rewrite ~1/sec wrote 287 GB for a 25 MB log in ~3.5h; fix is append-only incremental output with backoff. https://dev.to/alanwest/antigravity-cli-wearing-out-your-ssd-it-wrote-287-gb-for-a-25-mb-log-3556
- Sakana Code + Fugu Max v2 (2026-12-15, vendor): learned orchestration model over undisclosed fixed pool + Apache-2.0 harness; vendor numbers only, experimental. https://sakana.ai/sakana-code-release/

## Adopted rules

1. Debate is gated, not default: open debate only when the model can reliably verify, the sample lacks strong initial consensus, and an early-stop rule is set. Default baseline is single run / majority vote at equal budget. Spend first on deterministic verifiers and verified repair, not more debaters.
2. Long-running agents have a write budget, not just a token budget: logs/state are append-only, never full-rewrite on a hot path; monitor cumulative write_bytes / write amplification and stop on breach. Normal file size does not prove normal write volume.
3. Learned orchestration over an undisclosed model pool is unauditable dispatch: observation/cheap-worker candidate only until independently replicated; contaminated benchmarks must be excluded with the reason stated.
