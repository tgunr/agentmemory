---
type: file_edit
title: Fix temporary directory path resolution on macOS
description: Patching test_reveal_in_finder.py to use resolved paths
resource: agentmemory://observation/obs_mxoo629f_1feed2cc96de
tags: ["path resolution", "macOS symlinks", "TemporaryDirectory", "Python pathlib", "file_edit"]
timestamp: 2026-12-15T12:20:09.075843+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The code was patched to ensure that temporary directory paths are properly resolved. This prevents issues on macOS where /var is a symlink to /private/var, which can cause mismatches during file system operations or testing.

## Facts
- The previous implementation used the raw temp directory name directly.
- Added .resolve() to the base temporary directory path to handle macOS symlink differences (e.g., /var vs /private/var).
- Introduced self.base_tmp to store the resolved path.

## Concepts
- path resolution
- macOS symlinks
- TemporaryDirectory
- Python pathlib

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/test_reveal_in_finder.py`

_Importance: 5 · Confidence: 1_
