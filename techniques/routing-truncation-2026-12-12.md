# Route per turn, fail on truncation, expensive tools off by default (2026-12-12)

Sources:
- GitHub Copilot Fusion GA (2026-12-07): per-turn routing between single model, cheap-model+judge+repair cascade, and up-to-3-critic critique loop; user picks effort only. Vendor-cited AA Coding Agent Index 60 at $4.13/task. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
- LangGraph 1.3.3 / langchain-openai 1.8.9 (2026-12-12): v3 event streaming deprecated; streams ending without a finish reason now raise IncompleteStreamError by default. https://github.com/langchain-ai/langgraph/releases/tag/1.3.3
- Perplexity Agent API browser (2026-12-10): Chromium tool on by default at high+ effort, sandbox-billed even if unused; harness swap raised both score and cost per task on vendor bench. https://aiholics.com/perplexity-agent-api-browser-tool-chromium/

## Adopted rules

1. Coordinator triages difficulty per turn: easy turns run single-model; only hard turns get a heterogeneous judge/critic. Log cost per turn.
2. A truncated stream / missing finish signal is a failure routed to the correction queue, never silently treated as completion.
3. Expensive tools (browser, long-run modes) default off, enabled per task; harness is measured separately from model, with cost per task.
