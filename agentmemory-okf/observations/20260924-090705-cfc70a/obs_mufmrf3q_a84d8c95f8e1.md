---
type: FileRead
title: Gateway inbound command dispatch and pending reply interception
description: Read of run_inbound.py lines 1200-1275 covering idle slash commands, skill rewrites, and bang-shell execution.
resource: agentmemory://observation/obs_mufmrf3q_a84d8c95f8e1
tags: ["Hermes gateway inbound message processing", "slash command dispatch", "skill slash command resolution", "bang shell approval", "async executor contextvars", "liveness watchdog", "fileread"]
timestamp: 2026-09-24T14:31:43.665323+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

The observed gateway code shows how inbound messages are routed for pending replies and idle commands, including special handling for skill slash commands and local bang-shell execution. This matters because skill resolution can be expensive enough to trigger liveness watchdog failures, so it is moved to an executor with preserved context.

## Facts
- read_file used limit=120 and offset=1200 on ~/.hermes/hermes-agent/gateway/run_inbound.py, returning numbered lines starting at 1200 and truncated after line 1275.
- Lines 1200-1207 show skill-command handling: when a skill command builds a message, event.text is set and processing falls through to normal message handling; exceptions are logged at debug level as non-fatal.
- _hm_pending_reply_intercepts only proceeds when event.allow_gateway_control is true, then checks _hm_update_prompt_reply, _hm_clarify_reply, and _hm_slash_confirm_reply in order for replies owned by in-flight work.
- _hm_dispatch_idle_commands first tries _hm_dispatch_bang_shell, then resolves and dispatches canonical and quick/plugin commands; if unhandled it runs _hm_skill_slash_rewrite via _run_in_executor_with_context because skill-slash resolution is disk-bound, cold-scan-heavy, and can block the event loop past the liveness watchdog (#111091).
- _hm_dispatch_bang_shell handles submissions starting with a single exclamation mark and not double exclamation; an empty command sets event.text to USAGE_HINT.
- Bang execution imports check_bang_approval, is_bang_command, and run_bang_command from gateway.bang_shell; unapproved commands receive the approval message or a not-approved text, and the working directory comes from session env HERMES_SESSION_CWD before run_bang_command is called.

## Concepts
- Hermes gateway inbound message processing
- slash command dispatch
- skill slash command resolution
- bang shell approval
- async executor contextvars
- liveness watchdog

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 3 · Confidence: 1_
