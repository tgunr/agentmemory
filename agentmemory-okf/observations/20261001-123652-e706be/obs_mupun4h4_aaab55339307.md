---
type: file_edit
title: Simplify start_server_daemon signature by removing ffsa and sandbox_dir parameters
description: Edited /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py via patch tool
resource: agentmemory://observation/obs_mupun4h4_aaab55339307
tags: ["Python function signature refactoring", "Pyright static analysis", "dangling parameter references", "file_edit"]
timestamp: 2026-10-01T18:10:01.957821+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 6
confidence: 1
---
# Summary

A patch simplified start_server_daemon in cli.py by removing the ffsa and sandbox_dir parameters and associated mode-check/restart logic. However, other parts of the file still reference these parameters, causing Pyright undefined variable and call issue errors across multiple lines. The edit succeeded but left the file in an inconsistent state requiring further fixes.

## Facts
- Function start_server_daemon changed from (ffsa: bool = False, sandbox_dir: str | None = None) to () with no parameters
- Removed _normalize_server_config call, config comparison, restart logic, and time.sleep(1)
- Lint status ok but Pyright LSP diagnostics introduced 11 errors referencing undefined ffsa and sandbox_dir variables and missing parameters at call sites
- Affected error lines include 83, 85, 86, 99, 145, 185, 187, 399, 400 in cli.py
- File was previously read with offset/limit pagination (partial view warning)

## Concepts
- Python function signature refactoring
- Pyright static analysis
- dangling parameter references

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 6 · Confidence: 1_
