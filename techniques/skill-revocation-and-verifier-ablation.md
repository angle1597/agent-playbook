# Skill revocation, terminal secret isolation, and verifier ablation (2026-12-24 radar)

Sources: Hermes Agent v1.1.0 release notes via https://aiagentnews.io/stories/hermes-agent-v1-1-0-adds-a-beta-python-plugin-sdk-and-faster-computer-use (2026-12-23); Google Research NMR agents via https://chipdispatch.com/articles/95-accuracy-google-s-multi-agent-ai-solves-molecular-structures-from-nmr (2026-12-23, vendor-run, 20 problems).

## Rules

1. Skill supply chain = source allowlist + non-overridable revocation. A revoked skill must refuse to load even if already installed; if a revocation notice says the host may be compromised, rotate passwords/API keys from a clean device — deleting the skill is not remediation. Skills installed from a removed source stop receiving updates; migrate the source, do not keep running stale copies.
2. Subprocesses see zero secrets by default. Terminal/shell commands must not inherit agent, plugin, or MCP-header secrets; pass each variable explicitly through an allowlist (Hermes: `terminal.env_passthrough`). Same default for workspaces: never mount the home directory as the agent workspace.
3. Team gains require a deterministic verifier. In Google's 2x2 ablation, agent team + forward-simulation verifier scored 95% top-1, single agent + verifier 65%, single agent alone 50%, team without verifier 35% — the team alone was worst. Before splitting into a team, run the 2x2 (single/team x with/without verifier or judge) at matched budget; if there is no automatically scorable verifier, expect no team gain and default to one strong agent.
