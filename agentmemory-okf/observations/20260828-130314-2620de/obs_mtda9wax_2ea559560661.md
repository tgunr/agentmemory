---
type: FileRead
title: Read SKILL.md lines 107-116: CD marker and profile duplication
description: projects-use-workflow skill documentation
resource: agentmemory://observation/obs_mtda9wax_2ea559560661
tags: ["file reading", "profile duplication", "multi-profile propagation", "projects.py", "fileread"]
timestamp: 2026-08-28T18:26:56.071606+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

Read lines 107-116 of SKILL.md, revealing the CD: marker emission mechanism and a mandatory multi-profile propagation warning that projects.py is duplicated across profiles and edits to one copy do not propagate. The file is 182 lines total and the read was truncated, indicating more content follows at offset 117.

## Facts
- File path: /Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md
- Total lines: 182, file size: 8697 bytes
- Lines 107-116 show CD: marker emission via print statements when not --no-cd and project has a path
- Section "Multi-profile propagation (MANDATORY)" states projects.py is DUPLICATED across profiles
- Editing one copy of projects.py does NOT update other profile copies
- Read was truncated; hint suggests offset=117 to continue reading remaining lines

## Concepts
- file reading
- profile duplication
- multi-profile propagation
- projects.py

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md`

_Importance: 3 · Confidence: 1_
