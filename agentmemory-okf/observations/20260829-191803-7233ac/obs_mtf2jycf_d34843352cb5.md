---
type: FileRead
title: Read errors.log: file sync failures, WS crash, skill collision
description: Read of /Users/davec/.hermes/logs/errors.log starting at line 16595
resource: agentmemory://observation/obs_mtf2jycf_d34843352cb5
tags: ["file_sync tar Write error", "IMAP non-bytes payload", "WebSocket dispatch crash", "NameError undefined function", "quick command argument substitution", "skill command collision", "Copilot token exchange RAW token fallback", "fileread"]
timestamp: 2026-08-30T00:26:20.697789+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The log read shows repeated file sync tar write failures with rollback, a skipped IMAP payload, a WebSocket dispatch crash caused by an undefined quick-command substitution helper, a kanban slash-command collision, and Copilot token exchange fallback to RAW tokens. These point to transient environment failures plus at least one code path bug worth investigating.

## Facts
- Read started at log line 16595 with limit 40; output was truncated after line 16628.
- At 2026-08-29 19:18:30 and again 19:23:29-19:23:37, tools.environments.file_sync logged sync failed, rolled back state: tar create failed (rc=1): tar: Write error.
- At 19:20:41, hermes_plugins.email_platform.adapter logged a non-bytes IMAP payload for UID b'360294' and skipped it.
- At 19:22:10, tui_gateway.ws logged a ws dispatch crash for peer=127.0.0.1:59863 id=5257 method=command.dispatch; the traceback ended with NameError: name '_substitute_quick_command_args' is not defined at methods_tools.py line 512.
- The same traceback shows calls from tui_gateway/server.py dispatch line 2988, handle_request line 2937, and tui_gateway/ws.py handle_ws line 490.
- At 19:23:23, skill 'kanban' generated slash command '/kanban' that collides with a core Hermes command, so auto-registration was skipped; use '/skill kanban' instead.
- Copilot credential_pool warnings at 19:23:23-19:23:24 said token exchange degraded to RAW token because exchange was unavailable; enterprise-only models may return 400 model_not_available_for_integrator until recovery.

## Concepts
- file_sync tar Write error
- IMAP non-bytes payload
- WebSocket dispatch crash
- NameError undefined function
- quick command argument substitution
- skill command collision
- Copilot token exchange RAW token fallback

## Files
- `/Users/davec/.hermes/logs/errors.log`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/ws.py`

_Importance: 4 · Confidence: 1_
