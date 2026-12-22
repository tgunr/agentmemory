---
type: CommandRun
title: Switched Hermes project context to epoxy
description: Ran projects.py to select the epoxy project and update session cwd
resource: agentmemory://observation/obs_mtdaoe9n_7e97e25b7b66
tags: ["project context switching", "session management", "Hermes productivity skill", "commandrun"]
timestamp: 2026-08-28T18:38:12.536424+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

The agent ran the Hermes project selection script to activate the 'epoxy' project. The session was already linked to epoxy, and the working directory was updated to /Volumes/projects/epoxy. The nested shell level was reduced after execution, returning to the outer shell context.

## Facts
- Command executed: python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use epoxy
- Session 20260828_130314_2620de was already linked to project 'epoxy'
- Working directory changed to /Volumes/projects/epoxy
- AGENTS.md is available at /Volumes/projects/epoxy/AGENTS.md
- Nested shell level popped from 2 to 1 after command completion

## Concepts
- project context switching
- session management
- Hermes productivity skill

## Files
- `/Volumes/projects/epoxy`
- `/Volumes/projects/epoxy/AGENTS.md`
- `/Volumes/projects/Epoxy`

_Importance: 3 · Confidence: 1_
