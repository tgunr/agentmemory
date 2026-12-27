---
type: file_edit
title: Patched hermes-desktop skill docs with quick-command dispatch debugging notes
description: SKILL.md in skill 'hermes-desktop' updated (1 replacement)
resource: agentmemory://observation/obs_mtf2ylqm_56cfb899f0fe
tags: ["JSON-RPC command.dispatch", "HandlerRegistry rebound globals", "NameError module-local helper", "quick command dispatch debug", "file_edit"]
timestamp: 2026-08-30T00:37:44.202986+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 6
confidence: 1
---
# Summary

Patched the hermes-desktop skill's SKILL.md to document a desktop-only failure mode for exec quick commands and its root cause, so future debugging can find the real exception and apply the absolute-import fix.

## Facts
- Desktop slash commands of type exec (e.g. /classify, /route, /optimize) are dispatched via gateway command.dispatch JSON-RPC handler in tui_gateway/methods_tools.py, not the CLI exec path in gateway/run.py.
- A bare "internal error" in desktop is a generic -32603 from tui_gateway/ws.py when server.dispatch raises; real exception is in ~/.hermes/logs/errors.log (grep "ws dispatch crash method=command.dispatch").
- Root cause: handlers in methods_tools.py are rebound onto server.py globals by method_ctx.HandlerRegistry.install(), so module-local helpers referenced by bare name (e.g. _substitute_quick_command_args) are undefined → NameError.
- Fix by importing the helper via its absolute module path inside the handler.
- Editable install at /Users/davec/.hermes/hermes-agent can be patched in place; restart with launchctl kickstart -k gui/$UID/ai.hermes.gateway; verify by calling server._methods['command.dispatch'](rid, params) directly.
- Full recipe and verification harness in references/quick-command-dispatch-debug.md.
- Verification: npx vitest run src/app/chat/sidebar/order.test.ts.

## Concepts
- JSON-RPC command.dispatch
- HandlerRegistry rebound globals
- NameError module-local helper
- quick command dispatch debug

## Files
- `SKILL.md`
- `references/quick-command-dispatch-debug.md`

_Importance: 6 · Confidence: 1_
