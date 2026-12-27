---
type: file_edit
title: Add bang-shell dispatch and executor hop for skill-slash
description: Patch in gateway/run_inbound.py to handle !-prefixed submissions locally and move skill-slash work off the event loop
resource: agentmemory://observation/obs_mufdpo1k_93f6605a9d66
tags: ["bang shell commands", "executor thread hop with contextvars", "liveness watchdog", "skill slash resolution", "async command dispatch", "file_edit"]
timestamp: 2026-09-24T10:18:25.394666+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

The patch adds local execution for `!`-prefixed shell submissions in the inbound gateway and routes skill-slash resolution through a context-preserving executor hop to prevent event-loop stalls and liveness watchdog timeouts. It also updates the quick/plugin command dispatch to match the changed return arity. The change targets issue #111091 and passes lint.

## Facts
- Added `_hm_dispatch_bang_shell` to gateway/run_inbound.py: detects submissions starting with a single `!` (not `!!`), maps them to local execution via gateway.bang_shell.run_bang_command after check_bang_approval, reads session cwd from HERMES_SESSION_CWD via gateway.session.get_session_env, and writes output or `! exit N` back to event.text.
- `_hm_dispatch_idle_commands` now calls `_hm_dispatch_bang_shell` first and returns `(True, None)` when the bang command is handled.
- Changed the `_hm_dispatch_quick_and_plugin_commands` call to unpack two values (`_handled, _result`) instead of three, since it no longer returns a separate command.
- Skill-slash rewrite remains dispatched through `_run_in_executor_with_context` to avoid holding the event loop past the liveness watchdog (#111091) on large skill installs; the executor hop preserves profile contextvars.
- Patch reported lint status ok; modified file is /Users/davec/.hermes/hermes-agent/gateway/run_inbound.py.

## Concepts
- bang shell commands
- executor thread hop with contextvars
- liveness watchdog
- skill slash resolution
- async command dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 6 · Confidence: 1_
