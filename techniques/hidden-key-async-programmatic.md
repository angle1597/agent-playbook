# Hidden answer keys, programmatic tool calls, async results (2026-12-14)

Sources:
- Google Cloud, Designing Better Loops (2026-12-12): 1,300+ graded runs; 27 of 37 runs passing agent-written tests failed a hidden answer key; 20 identical workers caught 0/12 planted faults; specialized roles + heterogeneous disagreeable reviewer + mutation/hidden-key CI + structured memory on disk passed 255/255 hidden checks, 12/12 faults. Vendor-run, self-contained Python repos. https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding
- GitHub Copilot programmatic tool calling (2026-12-10, public preview, opt-in) and decision models (2026-12-12, public preview): run_program chains/loops/filters tools in restricted JS, nested calls keep permissions; decision models answer up to 32 structured questions with probabilities in one pass. https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/
- Anthropic async tools (2026-12-09): GA on Messages API, beta in Managed Agents; running result first, real result later; API is stateless, developer owns timeouts/retries; late results can be spoofed by untrusted tool text. https://agentscamp.com/news/2026-12-11-anthropic-async-tools-messages-api
- ASRI Agent Management Science (2026-12-01; cost analysis 2026-12-13): isolated exploration -> coupled small teams -> independent judge solved 78% vs 35% independent swarm on 23 hard ArXivMath problems, at 2.6-4.2x median cost of a four-agent team; blog, proofs unchecked by humans. https://enkitools.com/news/agent-teams-built-on-management-theory-solved-78-of-hard-84b8fa

## Adopted rules

1. Builder-written tests and self-reported checklists are not verification. Acceptance uses a hidden answer key the builder never saw, plus fault injection (mutation or equivalent) fed back as a repair list.
2. A second reviewer must be heterogeneous (different model family) or explicitly disagreeable; same-checklist same-family review is a rubber stamp.
3. Predictable tool chains/loops/filters run as a program returning only the result; high-risk writes never hide inside a loop — explicit approval and audit lines stay.
4. Small decisions (routing, gates) go to a decision model / cheap classifier, not a full chat turn; probabilities are estimates, check calibration before trusting thresholds.
5. Long tools return "running" and deliver results later instead of blocking; the caller owns timeout, retry, and authenticity checks — late results are untrusted input until task id and source verify.
6. Hard problems phase the team: isolated parallel exploration first (prevents groupthink), then small coupled teams, then an independent judge; generation and evaluation stay separate. Pay the multi-x cost only when the task value justifies it.
