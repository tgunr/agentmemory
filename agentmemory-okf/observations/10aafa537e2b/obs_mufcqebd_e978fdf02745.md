---
type: CommandRun
title: Grep slash command handling in gateway/run_busy.py
description: Searched ~/.hermes/hermes-agent/gateway/run_busy.py for slash/command patterns
resource: agentmemory://observation/obs_mufcqebd_e978fdf02745
tags: ["slash command dispatch", "command handler aliases", "destructive slash confirmation", "busy session slash handling", "commandrun"]
timestamp: 2026-09-24T09:50:59.828135+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Ran a grep to map slash command dispatch infrastructure in run_busy.py. The file implements a command handler registry with aliases, a busy-session slash dispatcher, access control per session source, and destructive-command confirmation gating for /new, /reset, and /undo. This surfaces the core mechanisms for how slash commands are routed, permitted, and confirmed in the Hermes gateway.

## Facts
- File searched: gateway/run_busy.py in ~/.hermes/hermes-agent
- _COMMAND_HANDLER_ALIASES (line 868): {"bg": "_handle_background_command", "sethome": "_handle_set_home_command"}
- Handler resolution (line 887): getattr with alias fallback to _handle_{name.replace("-", "_")}_command
- _dispatch_busy_slash_command (line 916): dispatches recognized slash commands while an agent is running
- _check_slash_access (line 1080): enforces source-based slash command access policy via gateway.slash_access
- _maybe_confirm_destructive_slash (line 1254): gates destructive commands /new, /reset, /undo behind destructive_slash_confirm approval
- Bare-word yes/no replies (line 535) synthesize /approve or /deny slash commands during dangerous-command approval
- Shared ordinary slash handlers include _handle_suggestions_command (line 1227) and _handle_blueprint_command (line 1240)

## Concepts
- slash command dispatch
- command handler aliases
- destructive slash confirmation
- busy session slash handling

## Files
- `~/.hermes/hermes-agent/gateway/run_busy.py`

_Importance: 4 · Confidence: 1_
