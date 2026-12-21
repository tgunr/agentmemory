---
type: file_edit
title: Add session-scoped cwd marker to projects.py cd output
description: Patch replaces a generic CD hint with a marker the terminal backend can parse.
resource: agentmemory://observation/obs_mtda8zre_cbb6c1c88773
tags: ["Python script edit", "cwd relocation", "terminal backend", "runtime marker", "argparse no_cd", "file_edit"]
timestamp: 2026-08-28T18:26:13.895790+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 6
confidence: 1
---
# Summary

Updated projects.py so cd output includes both a human-readable CD hint and a session-scoped cwd marker when a session id exists. This supports automatic cwd relocation through the local terminal backend, with the limitation that bare exec commands still require an explicit terminal cd. The edit applied successfully and lint passed.

## Facts
- Edited /Users/davec/.hermes/skills/productivity/projects/scripts/projects.py in replace mode around line 656.
- In the non--no-cd branch, kept print(f"CD: {path}") but changed its comment to a human-readable hint.
- Added a runtime-parseable marker printed only when session_id is truthy: __HERMES_CWD_{session_id}__<path>__HERMES_CWD_{session_id}__, with leading/trailing newlines.
- The marker is described as read by tools/environments/base.py _extract_cwd_from_output; terminal-tool execution auto-relocates the agent self.cwd, while a bare exec quick command still needs a separate terminal cd.
- Patch succeeded and lint status was ok; tool warned the file had only been read with offset/limit pagination and should be fully reread before overwriting.

## Concepts
- Python script edit
- cwd relocation
- terminal backend
- runtime marker
- argparse no_cd

## Files
- `/Users/davec/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 6 · Confidence: 1_
