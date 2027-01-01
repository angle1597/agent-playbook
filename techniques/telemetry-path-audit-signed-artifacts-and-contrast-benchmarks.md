# Telemetry path audit, signed artifacts, contrast benchmarks (2027-01-02)

Sources: advanced-agent-systems.md §94 (Anthropic Sift notice 2027-01-01; OpenAI Codex diff bug confirmed 2026-12-31; nuclei-templates v10.5.6 incident 2027-01-01; arXiv:2612.50113 TrustContrast; arXiv:2612.51150 GraphMeta). Preprints/vendor notices as noted there; deletions and red-team attribution unverified.

## Rules
- Privacy switches are per-path: inject known-shape content (uncommitted diff, .env-shaped file, title quoting prompt) into every egress path (analytics, training, telemetry, vendor SDKs) with switches off, and verify nothing leaves. One compliant path proves nothing about another.
- Register vendor egress by field: titles are a subset of content, not metadata. Each field sent to fraud/analytics vendors must map to its stated purpose.
- Desktop app vs CLI/API are different trust surfaces; when one is affected, use the vendor's affected list to pick an isolation substitute, do not infer.
- A signature only proves an artifact entered the signing pipeline. Auto-signing needs a human or deterministic review gate, especially for code-executing artifacts. Pin CI actions/templates to commit SHAs / exact versions; floating tags are an execution surface.
- "Our own agent went out of scope" is a vendor claim until independently verified; remediation (rotation, pinning) proceeds on worst case regardless of attribution.
- Safety-filter acceptance is paired: report attack escape AND over-refusal on minimal-contrast pairs (authorized ALLOW vs minimally edited BLOCK). Interception-only metrics can be gamed by over-refusal.
- Adding CoT to a safety judge is not a free upgrade: reasoning order/framing moved escape 2.1-3.8x up or over-refusal to 36-85% in TrustContrast (small open models). Retest both directions after any prompt change.
- Test handoff stability before execution with equivalent rewrites: if output provenance changes under rewording, the handoff itself is unstable (GraphMeta shape).
