---
type: file_edit
title: Added "use" command to projects.py help text
description: Documented new command for setting current session's project
resource: agentmemory://observation/obs_mtd88f8n_f71d34d9e742
tags: ["CLI help text", "project session tracking", "file_edit"]
timestamp: 2026-08-28T17:29:48.068827+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 2
confidence: 1
---
# Summary

A single line was added to the CLI help/usage text in projects.py to document the "use" command, which sets the current session's project for history tracking. The command accepts an optional session ID and note text. This was a documentation-only change with no lint errors.

## Facts
- Modified /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
- Added help line: "use <name> [--session ID] [--note TEXT] (set current session's project for history)"
- Inserted between "switch" and "detect" commands in help listing
- Lint status: ok

## Concepts
- CLI help text
- project session tracking

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 2 · Confidence: 1_
