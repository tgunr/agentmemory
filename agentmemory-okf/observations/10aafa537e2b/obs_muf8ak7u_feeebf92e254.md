---
type: CommandRun
title: Slash command CLI-only classification and bang shell handling inspected
description: grep on slash-commands.md docs, command registry in commands.py, and ! prefix checks in cli modules
resource: agentmemory://observation/obs_muf8ak7u_feeebf92e254
tags: ["CLI-only slash commands", "CommandDef registry cli_only flag", "bang shell ! prefix", "commandrun"]
timestamp: 2026-09-24T07:46:42.521099+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Inspected documentation and source to confirm which slash commands are CLI-only versus dual CLI/gateway, and located the "!" shell-prefix handling code. The docs classify /reload-skills as dual-use while /plugins and /reload are CLI-only; the registry enforces this via cli_only=True, and bang commands are recognized by startswith("!") checks in two files.

## Facts
- `/reload-skills` (alias `/reload_skills`) documented at slash-commands.md lines 120 and 289; `/plugins` at line 122
- Line 312 lists CLI-only commands: /skin, /snapshot, /export, /import, /reload, /tools, /toolsets, /browser, /config, /cron, /platforms, /paste, /image, /statusbar, /battery, /focus, /plugins, /indicator, /wake, /journey, /redraw, /clear, /history, /save, /copy, /handoff, /prompt, /pet, /hatch, /timestamps, /subscription, /quit
- Line 317 lists dual CLI + messaging gateway commands including /reload-skills, /reload-mcp, /status, /version, /whoami, etc.
- Command registry in hermes_cli/commands.py uses cli_only=True flag (e.g., voice, wake, tools, toolsets) to mark CLI-only commands
- Bang/! prefix detected in hermes_cli/cli_tui_mixin.py:1527 via text.strip().startswith("!") and in hermes_cli/bang_shell.py:29

## Concepts
- CLI-only slash commands
- CommandDef registry cli_only flag
- bang shell ! prefix

## Files
- `website/docs/reference/slash-commands.md`
- `hermes_cli/commands.py`
- `hermes_cli/cli_tui_mixin.py`
- `hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
