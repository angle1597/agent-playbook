# Hybrid oversight + model-alias swaps (2026-12-23 radar)

## 1. Security gate: code decides, AI only fills gaps
Source: Google DeepMind security oversight agent, 2026-12-21 (blog 2026-12-22).
https://blog.google/innovation-and-ai/models-and-research/google-deepmind/security-oversight-ai-agents/

- Inspect real actions before execution (command, link, send, delete), not just prompts/outputs. Three outcomes: Allow / Ask / Deny.
- Majority of decisions in deterministic code + security tools (allowlists for path/domain/command/recipient/amount); invoke AI reasoning selectively only where rules cannot decide. An AI judgement must not override a code Deny — a standalone AI monitor can itself be fooled.
- Vendor-reported: 4x fewer attacks through vs purely AI monitor (direct adversarial test), nearly 3x fewer successful prompt injections with existing safeguards (Gray Swan, Gemini 3.8 Flash), ~99% of live internal actions pass uninterrupted. Early assessment, not independently replicated.
- Acceptance test for any local gate: report both interception rate and interruption (false-ask) rate. A gate measured only on blocking degenerates into approval bureaucracy.

## 2. Model aliases swap silently: treat alias rollover as a release
Source: Microsoft Copilot Studio, GPT Chat Latest (Oct 2026) retired 2026-12-23, no extension, auto-migrated to Nov 2026.
https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-select-agent-model

- `latest`/alias pointers change the underlying model with no publish action and possibly no extension window — a breaking change by calendar, not by deploy.
- Either pin a concrete version / choose the long-window model, or schedule the alias rollover date as a release: run golden-task regression against the incoming version before the swap.
- Same for default-model flips in agent CLIs: after a default change, re-run known tasks before trusting scheduled-agent output.
