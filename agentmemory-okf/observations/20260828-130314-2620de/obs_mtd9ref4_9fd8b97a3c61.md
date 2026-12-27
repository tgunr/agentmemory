---
type: CommandRun
title: Tested projects.py use command with three modes
description: Verified CD marker emission, --no-cd suppression, and --note flag propagation
resource: agentmemory://observation/obs_mtd9ref4_9fd8b97a3c61
tags: ["project switching script", "CLI flags (--no-cd, --note)", "case-insensitive project name matching", "working directory change suppression", "commandrun"]
timestamp: 2026-08-28T18:12:33.085103+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

Ran three test modes of the projects.py 'use' command against project Epoxy to verify directory change behavior. Mode A confirmed the CD: marker is emitted when changing directories. Mode B confirmed --no-cd suppresses the directory change with an explanatory message. Mode C confirmed case-insensitive project name matching and that --no-cd combined with --note works correctly. All commands succeeded.

## Facts
- Script path: ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
- Project name 'Epoxy' resolves to path /Volumes/projects/epoxy (case-insensitive matching)
- Session ID 20260828_130314_2620de already linked to project 'Epoxy'
- AGENTS.md available at /Volumes/projects/epoxy/AGENTS.md
- Mode A (no flags): emitted CD: /Volumes/projects/epoxy marker
- Mode B (--no-cd): suppressed CD with message "(cd suppressed — rerun without --no-cd to change working dir)"
- Mode C (--no-cd --note): case-insensitive 'epoxy' matched, CD suppressed, --note flag propagated
- All three modes exited with code 0 and no errors

## Concepts
- project switching script
- CLI flags (--no-cd, --note)
- case-insensitive project name matching
- working directory change suppression

## Files
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`
- `/Volumes/projects/epoxy/AGENTS.md`

_Importance: 5 · Confidence: 1_
