---
type: file_edit
title: Updated CD marker documentation in SKILL.md
description: Patched documentation to add session_id-based runtime-parseable CWD marker
resource: agentmemory://observation/obs_mtdaa0ud_03917c41e4e9
tags: ["documentation update", "runtime-parseable marker", "session_id", "file_edit"]
timestamp: 2026-08-28T18:27:01.954872+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 4
confidence: 1
---
# Summary

Patched SKILL.md documentation to describe the CD marker emission with session_id, adding a runtime-parseable marker format __HERMES_CWD_{session_id}__ that base.py reads, alongside the existing human-readable CD hint.

## Facts
- File modified: /Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md
- Added session_id variable formatted as __HERMES_CWD_{session_id}__
- Added runtime-parseable marker print statement: print(f"\n{m}{path}{m}\n")
- Added comment # human-readable hint to the CD print statement
- Documentation note states base.py reads the runtime-parseable marker

## Concepts
- documentation update
- runtime-parseable marker
- session_id

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md`

_Importance: 4 · Confidence: 1_
