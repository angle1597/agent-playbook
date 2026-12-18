# Agent systems radar 2026-12-18: retire-and-replace, task handles, discovery funnel

Sources checked 2026-12-18 08:10 CST. Full record: advanced-agent-systems.md §35 (local).

## 1. Long-running subagents should retire, not persist (Microsoft Agensh 1.5)
- arXiv:2612.26966 (2026-12-16), release 2026-12-15, github.com/microsoft/Agensh. Preprint, vendor-run, 5 hardest ProgramBench tasks.
- Equal budget control: 96 agent-hours either as 1 agent x 96h or 16 agents x 6h; averaged, every cost-performance frontier point except the single agent's first checkpoints was a 16-agent team.
- The 1.5 change vs 1.0: each agent decides when its claimed work is done, commits, publishes durable findings to shared context, and retires; harness spawns a fresh-context replacement. 1.0 agents persisted and kept refining their first claimed area.
- Numbers (self-reported): Opus 5.5 ProgramBench 75.7% at $2,140/task vs 1.0 75.0% at $2,542.
- Rule: cap subagent tenure by work block, hand off via shared files, replace with fresh context. Scale team size only with an equal agent-hours control; team size is a test-time scaling dimension to budget, not a default.

## 2. Long tool calls return handles, not blocking waits (MCP TypeScript SDK 2.6.0)
- Released 2026-12-17, protocol 2026-07-28, experimental extensions: Events (SEP-3415: webhook/push/poll, Mcp-Name header required, webhook SSRF hardening + retries), Tasks (SEP-2663: tools return durable task handles, tasks/get|update|cancel + waitFor, principal-scoped), Skills via extensions:[skills] (attach() deprecated).
- Rule: design local tool/subtask interfaces as handle + poll/event wake, bind handles to the calling principal, pin exact versions for experimental protocol parts.

## 3. Mass agent output needs a counted funnel (Anthropic Claude Conjectures)
- Announced 2026-12-17: ~2.3M agent leads -> ~331k promising -> ~60k posted for human review -> ~690 closely reviewed by 17 scientists -> 270 published conjectures; 4 with preliminary lab support; up to $100M in external validation grants.
- Caveats stated in coverage: importance mostly self-graded by Claude with uncalibrated probabilities; model comparisons confounded.
- Rule: report every funnel stage count and rejection reason; final grading must not be by the producing agents; external validation is a real budgeted cost.

## Also noted
- Mistral Studio Workflows GA 2026-12-17 (Temporal durable orchestration; per-execution pricing from 2027-02-01: $0.04 self-hosted / $0.10 managed, tokens separate). Budget orchestration fees separately from token fees.
- Claude Code 2.1.349 raised default concurrent subagents 20 -> 64 (32 on <=4GB). Do not follow vendor defaults: set concurrency from quota and verifier capacity explicitly.
