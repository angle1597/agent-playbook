# Skill distribution integrity is not safety; guardrails must fail closed (2026-12-19)

Sources:
- MCP Python SDK v2.4.0 (2026-12-18): Skills extension SEP-2640 (Beta) lets servers publish Agent Skills beside tools; clients verify file size + SHA-256. Extensions/middleware provisional. Drops Python 3.10 (installers silently stay on 2.3.0). Percent-encoded resource URIs now resolve. https://aicoder.com/news/news-20261219-mcp-python-sdk-2-4-0-oauth-skills-extensions
- n8n Agents guardrails Preview in 3.7 (2026-12-18, official blog): block/redact/review rules over messages, replies, tool calls and results, plus approvals and budgets; but guardrails do not run when human review is disabled, and a tool call continues if its review request cannot reach a reviewer. https://blog.n8n.io/new-in-n8n-agents-guardrails/
- Google Cogentic (2026-12-18, Google Research): multi-agent proof discovery results verified by domain experts or Lean 4, not self-assessment; no cost/attempt counts published. https://letsdatascience.com/news/google-research-says-gemini-based-cogentic-system-proved-ope-8a4eb1ae

## Adopted rules

1. A checksum on a distributed skill proves the file matches what the server published, not that its instructions are safe. Third-party server skills get the same trust grading as third-party instruction files; pin publisher + digest, review before first load.
2. Guardrail/approval acceptance must test the fail-open paths: reviewer unreachable, feature switch off, checker erroring. Default must be block-and-report, never continue. A vendor preview choosing fail-open is a warning, not a template.
3. URI/path filters normalize before matching (percent-encoding, scheme-relative forms); a filter that only matches the literal form is bypassable by construction.
4. Multi-agent output without an independent verifier (formal checker, held-out test, human expert) is a candidate, not a result. Report attempts and verification status alongside any claimed win.
