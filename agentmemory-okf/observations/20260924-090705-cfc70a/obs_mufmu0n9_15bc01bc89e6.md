---
type: Search
title: Bang shell command handling wiring across codebase
description: grep for bang_shell / parse_bang / run_bang / handle_bang in tui_gateway, gateway/run_inbound.py, and desktop apps
resource: agentmemory://observation/obs_mufmu0n9_15bc01bc89e6
tags: ["bang shell command handling", "shell escape prefix (!)", "gateway inbound dispatch", "desktop composer submit", "search"]
timestamp: 2026-09-24T14:33:44.895665+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

Searched the codebase for bang shell (! command) handling to trace how shell escape commands are wired from the TUI gateway through the desktop composer. Found test coverage for is_bang_command/parse_bang_command/run_bang_command, a handle_bang_shell hook on the CLI, and _hm_dispatch_bang_shell in gateway/run_inbound.py, plus desktop submit entry points but the desktop-specific bang handling grep was truncated before showing conclusive results.

## Facts
- Tests in tests/hermes_cli/test_bang_shell_mode.py import bang_shell_enabled, is_bang_command, parse_bang_command, run_bang_command from hermes_cli.bang_shell
- tests/hermes_cli/test_subagent_notification_display.py sets cli.handle_bang_shell = lambda text: False
- gateway/run_inbound.py line 1227 calls self._hm_dispatch_bang_shell(event, source); line 1244 defines _hm_dispatch_bang_shell returning bool
- Desktop composer submit path found in apps/desktop/src/app/chat/index.tsx and several contrib/quick-entry files
- Desktop grep for startsWith.*! / isBang / bang returned apps/desktop/src/app/routes.ts:116 (truncated output)

## Concepts
- bang shell command handling
- shell escape prefix (!)
- gateway inbound dispatch
- desktop composer submit

## Files
- `tests/hermes_cli/test_bang_shell_mode.py`
- `tests/hermes_cli/test_subagent_notification_display.py`
- `gateway/run_inbound.py`
- `apps/desktop/src/app/chat/index.tsx`
- `apps/desktop/src/app/routes.ts`

_Importance: 5 · Confidence: 1_
