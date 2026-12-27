---
type: FileRead
title: Read config.yaml quick_commands section
description: Lines 597-626 of /Users/davec/.hermes/profiles/develop/config.yaml
resource: agentmemory://observation/obs_mt4iwze0_bd2887065b7a
tags: ["quick_commands", "exec command shortcuts", "model selection routing", "prompt classification", "session management", "fileread"]
timestamp: 2026-08-22T15:18:54.500651+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

Read a portion of the develop profile config.yaml exposing the quick_commands block. It defines exec-type shortcuts for model routing, prompt classification/optimization, session movement, and project listing/stats. The output was truncated before project-stats command completed and the file continues to line 1026.

## Facts
- File: /Users/davec/.hermes/profiles/develop/config.yaml (1026 lines total, 25869 bytes)
- Section: quick_commands starting at line 597
- Commands defined: route, classify, optimize, session-merge, session-move, project-list, project-stats
- route: runs router.py with prompt arg, suggests task type/provider/model
- classify: runs classify.py with prompt arg, suggests MCP servers to enable
- optimize: runs optimize.py with prompt arg, suggests model + MCP servers in one pass
- session-merge: runs session_move.py merge
- session-move: runs session_move.py move
- project-list: runs projects.py list
- project-stats: type exec, command details truncated at end of read
- All commands are type: exec invoking python3 scripts
- Read was truncated; continuation at offset 627 needed for full section

## Concepts
- quick_commands
- exec command shortcuts
- model selection routing
- prompt classification
- session management

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 3 · Confidence: 1_
