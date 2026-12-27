---
type: file_edit
title: Resolved merge conflict in _IDLE_COMMANDS in run_busy.py
description: Patch replaced conflict markers with the union of idle commands from both branches
resource: agentmemory://observation/obs_mxix8t4h_7b9f31daa5c4
tags: ["merge conflict resolution", "Python tuple constant", "CLI TUI Desktop command allowlist", "file_edit"]
timestamp: 2026-12-11T11:47:36.689786+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

A patch was applied to resolve an unresolved merge conflict in the idle-command allowlist of the gateway busy handler. The resulting _IDLE_COMMANDS tuple contains the union of command names from both branches and lints cleanly.

## Facts
- Patch applied to /Users/davec/.hermes/hermes-agent/gateway/run_busy.py near line 1292 inside the _IDLE_COMMANDS tuple.
- Conflict markers from branches HEAD and 139be47311 (feat(projects): /projects lists and switches Projects on TUI, CLI and Desktop) were removed.
- Resulting tuple keeps "platforms" from HEAD and adds "codex-runtime", "topup", "reload-mcp", "reload-skills", "sessions", and "projects" from the feature branch.
- Patch returned success true with lint status ok and the file listed as modified.

## Concepts
- merge conflict resolution
- Python tuple constant
- CLI TUI Desktop command allowlist

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_busy.py`

_Importance: 6 · Confidence: 1_
