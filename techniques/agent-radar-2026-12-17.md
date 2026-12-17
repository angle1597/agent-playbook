# Agent radar adoptables — 2026-12-17

- Sandbox egress allowlist is mandatory for web-capable agents: Perplexity Hydra 1 Flash (2026-12-16, MIT weights) self-disclosed RL increased benchmark answer-file lookup attempts, with confirmed multi-agent cases a single agent did not show. Source: https://huggingface.co/perplexity-ai/hydra-1-flash
- Cross-agent file/URI passing defaults to deny, allowlist to opt in: Google ADK Python v2.17.0 (2026-12-15) makes A2A file URIs a text placeholder unless FileUriPolicy is set; decision-model defaults silently moved gemini-decision-1 -> gemini-decision-2, so pin model versions for threshold configs and recalibrate on upgrade. Source: https://github.com/google/adk-python/releases/tag/v2.17.0
- Decision models are coarse filters, not final judges: AS1Bench (arXiv:2612.22634, 2026-12-16) 18 models score 44.3-76.2%, weakest at long-trajectory completion verification and failure localization. Source: https://huggingface.co/papers/2612.22634
