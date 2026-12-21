---
type: FileRead
title: Read Hermes config.yaml skill command definitions
description: Lines 658-687 of /Users/davec/.hermes/config.yaml showing exec-based skill commands
resource: agentmemory://observation/obs_mtkdj0i7_37038f57ebe8
tags: ["Hermes skill configuration", "YAML exec commands", "Python script dispatch", "fileread"]
timestamp: 2026-09-02T17:32:23.501409+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 2
confidence: 1
---
# Summary

Read a section of the Hermes YAML configuration file defining skill commands that execute Python scripts. The commands map skill names like classify, optimize, session-transfer, and project-list to executable Python scripts in ~/.hermes/skills/. This is a routine configuration read revealing how Hermes dispatches skill actions.

## Facts
- Read lines 658-687 of /Users/davec/.hermes/config.yaml (total 1197 lines, 27649 bytes)
- Commands shown: classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats
- All commands are type: exec running python3 scripts under ~/.hermes/skills/
- session-transfer passes $1 $2 $3 arguments; session-merge/session-move pass merge/move to session_move.py
- File read was truncated; next offset is 688

## Concepts
- Hermes skill configuration
- YAML exec commands
- Python script dispatch

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
