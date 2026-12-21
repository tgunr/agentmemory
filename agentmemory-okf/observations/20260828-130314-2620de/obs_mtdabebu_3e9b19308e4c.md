---
type: CommandRun
title: Verified epoxy session CWD relocation via hermes projects script
description: Ran projects.py use epoxy --session 20260828_130314_2620de and parsed __HERMES_CWD_ marker output
resource: agentmemory://observation/obs_mtdabebu_3e9b19308e4c
tags: ["session management", "CWD marker parsing", "shell relocation", "hermes skills", "commandrun"]
timestamp: 2026-08-28T18:28:06.087631+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

A Python script invoked the hermes projects skill to switch to the epoxy session, extracted the working directory from a CWD marker in the output, and confirmed the live shell backend would relocate from CarltonCrafted to /Volumes/projects/epoxy. This validates the session-based CWD switching mechanism for the epoxy project.

## Facts
- Command executed: python3 - "$S" with S=~/.hermes/skills/productivity/projects/scripts/projects.py
- Session ID used: 20260828_130314_2620de
- BEFORE self.cwd: /Volumes/projects/CarltonCrafted
- AFTER self.cwd: /Volumes/projects/epoxy
- backend would relocate live shell -> True
- Exit code: 0, auto-approved by smart approval due to heredoc script execution flag

## Concepts
- session management
- CWD marker parsing
- shell relocation
- hermes skills

## Files
- `/Volumes/projects/Epoxy`
- `/Volumes/projects/CarltonCrafted`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
