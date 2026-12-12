# Enforcement tools, event wakeups, sandbox is not approval (2026-12-13)

Sources:
- DeepMind, AI Agents Can Self-Govern, arXiv:2612.07908 (2026-12-04): 100 agents, 5% seeded cheaters; with retract/sanction/vote tools peer juries removed every fraudulent proof and offender with zero false sanctions; coordinated coalitions captured the juries until 7 independent jurors were added. Self-governance limited to operations level, humans keep rules/infrastructure. https://arxiv.org/html/2612.07908
- Vercel Board MCP Events (2026-12-09): agents subscribe to board/channel/thread; signed webhook carries a pointer only, content fetched separately under existing MCP read permission; replaces polling. https://vercel.com/changelog/vercel-board-now-supports-mcp-events
- Claude Code 2.1.345/2.1.346 (2026-12-10/12): auto mode no longer auto-approves sandboxed Bash; hook approvals from skills/commands/agents ignored; Linux sandbox pins system bwrap/socat (breaking). https://dev.classmethod.jp/articles/20261212-cc-updates-v2-1-346/

## Adopted rules

1. Monitoring without enforcement is not governance: reviewers need ready tools to retract/rollback bad outputs, stop tasks, and revoke credentials; judges must be interest-isolated from the judged (independent/heterogeneous), or a coalition captures them.
2. Wake resident agents by event subscription, not polling; the event carries a pointer only, content is fetched under existing permissions, and a wakeup never by itself authorizes a write.
3. Sandbox is isolation, not approval: unattended-write blacklists still apply inside a sandbox, and approvals bundled in skills/hooks do not count.
