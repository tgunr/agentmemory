---
type: CommandRun
title: Verified project-list quick command in develop profile
description: Ran in ~/.hermes; old session_move.py references confirmed removed
resource: agentmemory://observation/obs_mt4mw46m_4e9ad89533d3
tags: ["Hermes quick commands", "YAML profile configuration", "project registry", "session_move.py removal", "commandrun"]
timestamp: 2026-08-22T17:10:12.523168+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 4
confidence: 1
---
# Summary

Confirmed the old broken session_move.py references are fully removed from Hermes config files, then validated the develop profile's /project-list quick command dispatches to projects.py list. The command successfully listed three projects from the develop profile registry, confirming the quick-command wiring works end-to-end.

## Facts
- No remaining references to ~/.hermes/session_move.py in config.yaml or profiles/*/config.yaml
- develop profile quick_commands project-list command: python3 ~/.hermes/skills/productivity/projects/scripts/projects.py list
- projects.py list output shows 3 active projects: CameraGrid (uv-printing), Factor (—), VoidBreath (ios)
- Project registry path: /Users/davec/.hermes/profiles/develop/projects.yaml
- Command exit code: 0

## Concepts
- Hermes quick commands
- YAML profile configuration
- project registry
- session_move.py removal

## Files
- `~/.hermes/config.yaml`
- `profiles/develop/config.yaml`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/develop/projects.yaml`

_Importance: 4 · Confidence: 1_
