---
type: file_edit
title: Added root cause #3 docs to slash command dispatch SKILL.md
description: Documented why quick_commands run but don't appear in autocomplete popover
resource: agentmemory://observation/obs_mtf8hiem_9d858759e913
tags: ["slash command autocomplete", "quick_commands visibility", "get_skill_commands", "orphan SSH backend", "SKILL.md skill registration", "file_edit"]
timestamp: 2026-08-30T03:12:24.427120+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

A documentation patch added root cause #3 to the slash command dispatch SKILL.md, explaining that quick_commands execute via command.dispatch but are invisible in the slash autocomplete popover because get_skill_commands() never reads them. The entry also covers the profile-global skill scan, two remediation paths (SKILL.md shim or source patch), and the stale orphan-backend trap that prevents visibility fixes from taking effect.

## Facts
- File edited: /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md
- Added section "Root cause #3: command RUNS but is absent from the autocomplete popover"
- get_skill_commands() reads skill bundles, skill commands, plugin commands, and built-in COMMANDS registry but NOT quick_commands
- command.dispatch RPC reads quick_commands, so quick_command-only commands run but aren't offered in popover
- commands.catalog (methods_tools.py) reads quick_commands under "User commands", so /commands lists them
- get_skill_commands() scans ~/.hermes/skills/ globally, ignoring active profile
- Two fixes: add SKILL.md shim with name: <slug>, or patch methods_complete.py to merge quick_commands from active profile config
- Stale-backend trap: desktop SSH backend (--isolated, keyed by ownershipId) scans skills once at startup; orphan backend (PPID 1) bound to profile's ssh endpoint causes stale scan
- Fix for stale backend: kill orphan backend PID and relaunch desktop or profile window

## Concepts
- slash command autocomplete
- quick_commands visibility
- get_skill_commands
- orphan SSH backend
- SKILL.md skill registration

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 5 · Confidence: 1_
