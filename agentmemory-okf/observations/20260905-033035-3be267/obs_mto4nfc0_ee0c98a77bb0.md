---
type: CommandRun
title: git diff shows unmerged files after merge conflict
description: Ran git diff --name-only --diff-filter=U in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mto4nfc0_ee0c98a77bb0
tags: ["git merge conflicts", "git diff --diff-filter=U", "commandrun"]
timestamp: 2026-09-05T08:34:57.500595+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 4
confidence: 1
---
# Summary

A terminal command identified files currently in a merge-conflict state within the hermes-agent repository. The --diff-filter=U flag specifically lists paths with unmerged changes, indicating an in-progress merge that requires manual resolution before continuing.

## Facts
- Command: git diff --name-only --diff-filter=U
- Exit code: 0, no error
- 6 files have unmerged changes: cli.py, gateway/platforms/bluebubbles.py, gateway/run.py, tools/environments/local.py, tools/send_message_tool.py, tui_gateway/methods_tools.py

## Concepts
- git merge conflicts
- git diff --diff-filter=U

## Files
- `cli.py`
- `gateway/platforms/bluebubbles.py`
- `gateway/run.py`
- `tools/environments/local.py`
- `tools/send_message_tool.py`
- `tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
