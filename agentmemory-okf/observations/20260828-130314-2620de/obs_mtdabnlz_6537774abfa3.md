---
type: CommandRun
title: Failed cd via project switch script output pollution
description: Terminal command attempted to relocate session using projects.py switch epoxy
resource: agentmemory://observation/obs_mtdabnlz_6537774abfa3
tags: ["shell command substitution", "projects.py switch script output format", "cd builtin argument parsing", "commandrun"]
timestamp: 2026-08-28T18:28:18.116750+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

A terminal command tried to change directories to the output of a project-switching Python script. The script printed extra metadata (AGENTS.md notice) along with the path, and command substitution captured the newline and parenthetical text, causing cd to fail. The session remained in /Volumes/projects/Epoxy. This reveals that projects.py switch emits human-friendly text alongside the path, which breaks shell command substitution.

## Facts
- Command ran: cd "$(python3 ~/.hermes/skills/productivity/projects/scripts/projects.py switch epoxy)"
- Script output included newline and extra text: /Volumes/projects/epoxy\n(AGENTS.md available: /Volumes/projects/epoxy/AGENTS.md)
- cd failed: bash reported No such file or directory due to newline/parenthetical in argument
- Final pwd was /Volumes/projects/Epoxy (session was already there; failed cd did not move it)
- Exit code was 0; command was flagged by parser and auto-approved by smart approval

## Concepts
- shell command substitution
- projects.py switch script output format
- cd builtin argument parsing

## Files
- `~/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
