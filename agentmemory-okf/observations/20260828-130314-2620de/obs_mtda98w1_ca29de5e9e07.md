---
type: CommandRun
title: Verify /pu epoxy session cwd marker
description: Ran projects.py use epoxy for session 20260828_130314_2620de
resource: agentmemory://observation/obs_mtda98w1_ca29de5e9e07
tags: ["Hermes project session", "terminal working directory marker", "projects.py CLI", "session-to-project linking", "commandrun"]
timestamp: 2026-08-28T18:26:25.726934+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

Ran a post-tool diagnostic that invoked the project CLI to load project 'epoxy' for an existing session. The session was already linked to the project and resolved to /Volumes/projects/epoxy, distinct from the parent /Volumes/projects/Epoxy. The generated cwd marker was emitted and successfully extracted, confirming the backend parse path.

## Facts
- The command ran python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use epoxy --session 20260828_130314_2620de from cwd /Volumes/projects/Epoxy.
- Output reported: Now using project 'epoxy'; session 20260828_130314_2620de already linked to 'epoxy'; session cwd -> /Volumes/projects/epoxy; path: /Volumes/projects/epoxy.
- AGENTS.md was reported available at /Volumes/projects/epoxy/AGENTS.md.
- The runtime marker emitted was __HERMES_CWD_20260828_130314_2620de__/Volumes/projects/epoxy__HERMES_CWD_20260828_130314_2620de__.
- Extracting the marker with tr, grep, and sed returned /Volumes/projects/epoxy; exit code was 0.

## Concepts
- Hermes project session
- terminal working directory marker
- projects.py CLI
- session-to-project linking

## Files
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `/Volumes/projects/epoxy/AGENTS.md`

_Importance: 3 · Confidence: 1_
