# Portable hooks are guardrails, not sandboxes (2026-12-21)

Source: Agent Plugins 1.1 (Vercel changelog, 2026-12-16) — portable `hooks.json`
(SessionStart/UserPromptSubmit/PreToolUse/PostToolUse/Stop) + six tool profiles
across 5/14 compatible clients; spec leaves fail-open vs fail-closed
client-defined, tool profiles optional and omit MCP server names/file contents,
same-event handlers may run concurrently with no ordering. Secondary test:
a shell-profile-only PreToolUse guard saw nothing when the same `rm -rf`
arrived without a profile. https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents

Rules:
- Never assume an installed hook blocks anything: test in every client that
  the profile actually arrives, and keep a native-field fallback.
- Choose fail-closed explicitly for safety guards; unspecified error handling
  is a hole, not a default.
- Do not build order-dependent handler chains; concurrency is allowed.
- Hooks complement, never replace, sandbox/permission enforcement.
