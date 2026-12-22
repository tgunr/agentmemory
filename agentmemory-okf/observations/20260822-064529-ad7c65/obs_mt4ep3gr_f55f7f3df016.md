---
type: CommandRun
title: Read slash command routing logic in tui_gateway/methods_tools.py
description: Lines 1153-1226 of slash.exec handler in Hermes agent TUI gateway
resource: agentmemory://observation/obs_mt4ep3gr_f55f7f3df016
tags: ["slash command routing", "command.dispatch", "HERMES_HOME profile binding", "TUI gateway", "skill/bundle command resolution", "commandrun"]
timestamp: 2026-08-22T13:20:48.072054+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

Read the slash.exec handler portion of tui_gateway/methods_tools.py showing how slash commands are classified and routed. Pending-input commands and matched skill/bundle commands bypass the slash worker and go to command.dispatch. Worker-blocked snapshot restore/rewind subcommands are rejected with error 4018. The code also rebinds HERMES_HOME to the session profile before resolving skill commands to fix a context propagation issue.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Error 4004 returned for empty command before slash command processing
- _PENDING_INPUT_COMMANDS route directly to command.dispatch to avoid frontend retry failures
- _WORKER_BLOCKED_COMMANDS with subcommands "restore" or "rewind" return error 4018
- Skill/bundle commands resolved via resolve_bundle_command_key when hermes CLI resolve_command returns None
- HERMES_HOME is rebound to session's profile_home before get_skill_commands() (issue #88023)
- Plugin commands return normal slash.exec output so TUI keeps the pager path

## Concepts
- slash command routing
- command.dispatch
- HERMES_HOME profile binding
- TUI gateway
- skill/bundle command resolution

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
