# Runtime discovery and handoff cost (2027-01-01 radar §92)

## Discover tools/skills/data at runtime, don't stuff context (HF ARD 1.0, 2026-12-30)
- Tool/skill/data-source selection belongs in a searchable catalog whose entries carry provenance, version and trust declarations (ARD: AI Catalog entries, publisher-bound urn:air, trustManifest, federated POST /search); context holds only the few selected descriptions. Entries without provenance/version/compliance = unverified.
- A data-discovery layer returns description cards (where, how to fetch, caveats) and the agent fetches live numbers from the publisher; do not build a second-hand copy table that goes stale. HF vendor test: 18 multi-step questions, wall time -65%, context+output tokens -56% (unreplicated).
- Source: https://huggingface.co/blog/agentic-resource-discovery

## Cheap-first handoff is a protocol, judged at equal expected cost (CATOM, arXiv:2612.47866, 2026-12-30)
- Test handoff timing + handoff content + review flag as one protocol against an equal-expected-cost fixed mixture baseline; comparing only to the expensive model alone overstates the gain (cost -33.7..79.6% but resolve rate fell in 4/8 settings; equal-cost +1.17..2.86pts in 7/8).
- Handoff packages must carry investigation findings (what was ruled out, where evidence is), not only execution evidence (+4.5/+6.3pts resolve in the reported pair). Report cost drop and resolve-rate drop as a pair; pre-test on your own task set before adopting.
- Source: https://arxiv.org/abs/2612.47866

## Prepaid credit packs stop being a discount when repriced to pay-as-you-go (Microsoft, effective 2027-01-01)
- Copilot Credit capacity pack 25,000 credits $200->$250/month = $0.01/credit = PAYG rate; unused pack credits expire monthly, so an under-used pack is a loss. Before renewing any prepaid agent-credit pack, recompute actual monthly usage x PAYG price; "prepay is cheaper" assumptions expire on the repricing date. Channel narrowing (P3 EA-only, tier discounts removed) goes in the procurement register.
- Source: https://aireviewatlas.com/news/microsoft-copilot-credits-price-increase/
