---
type: discovery
title: Slash command autocomplete visibility explained
description: hermes-slash-command-dispatch skill reference viewed
resource: agentmemory://observation/obs_mtlmaayg_632c53e8d813
tags: ["slash command autocomplete visibility", "skill command registration", "quick_commands", "Hermes agent get_skill_commands", "stale backend orphan", "discovery"]
timestamp: 2026-09-03T14:25:19.861442+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The skill reference document explains why a slash command can execute when typed but not appear in the / autocomplete popover. It details the three command exposure surfaces, the global skill scan behavior, stale backend traps, and provides diagnostic commands plus two fixes (SKILL.md shim or source change in methods_complete.py).

## Facts
- Three command exposure surfaces differ: / popover uses get_skill_commands() (skill commands only), /commands list reads quick_commands + skill commands, typing reads both
- A quick_commands-only command runs when typed and appears in /commands but is invisible in the / popover
- get_skill_commands() scans ~/.hermes/skills/ globally, not scoped to the active profile
- The desktop opens a per-window SSH backend that scans skills once at startup; no cache flush exists, restart is required
- Orphan backends (PPID 1) can bind to a profile's ssh endpoint and serve a stale scan; fix is kill <orphan_pid> then relaunch
- Two fixes: add a SKILL.md shim under ~/.hermes/skills/<slug>/ with name: <slug>, or merge quick_commands into completion items in tui_gateway/methods_complete.py
- Setting HERMES_HOME to a profile dir makes get_skill_commands() return ABSENT for every command; probe with default HOME instead

## Concepts
- slash command autocomplete visibility
- skill command registration
- quick_commands
- Hermes agent get_skill_commands
- stale backend orphan

## Files
- `references/autocomplete-visibility.md`
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/autocomplete-visibility.md`

_Importance: 5 · Confidence: 1_
