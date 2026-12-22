---
type: CommandRun
title: Verified reminders-kanban plugin prerequisites on Linux host
description: Command checked for agent-settings.json and platform support in helper_setup.py
resource: agentmemory://observation/obs_mxu4u5ih_a3fd4ccc1299
tags: ["reminders-kanban plugin", "platform compatibility check", "helper_setup.py", "commandrun"]
timestamp: 2026-12-19T08:05:37.769051+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A terminal command checked plugin prerequisites and found that agent-settings.json is missing and that the reminders-kanban plugin only supports macOS Darwin 14+, so it cannot run on this Linux host. The supported_platform guard at line 115 of helper_setup.py enforces the Darwin restriction.

## Facts
- Host platform is Linux; command ran from cwd /home/davec
- File /home/davec/.hermes/reminders-kanban/agent-settings.json does not exist
- supported_platform() in ~/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/helper_setup.py line 115 returns False on non-Darwin systems
- Plugin requires macOS Darwin with major version >= 14
- Command was auto-approved via saved 'always' approval for script execution via -c flag

## Concepts
- reminders-kanban plugin
- platform compatibility check
- helper_setup.py

## Files
- `/home/davec/.hermes/reminders-kanban/agent-settings.json`
- `~/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/helper_setup.py`

_Importance: 4 · Confidence: 1_
