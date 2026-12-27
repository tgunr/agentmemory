---
type: FileRead
title: Read Windows managed Node healing functions in hermes_constants.py
description: Lines 601-682 of hermes_constants.py
resource: agentmemory://observation/obs_mugbuerf_d9a74435a85b
tags: ["Windows managed Node", "staging-first swap", "self-healing runtime", "fileread"]
timestamp: 2026-09-25T02:13:53.591571+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read a section of hermes_constants.py implementing Windows managed Node self-healing: staging a portable Node zip, atomically swapping it into place, and rolling back on failure. The design uses sibling directories and rename-based swaps to avoid gutting the install on interruption.

## Facts
- _stage_windows_node_zip(home, node_arch) downloads the target-major portable Node zip from nodejs.org into a sibling node.new-* directory; returns None on failure.
- _swap_node_tree(target, staged) renames the live tree aside to node.old-*, moves staged into place; returns None when in use, False on move failure with rollback.
- _heal_managed_node_windows redownloads portable Node into %HERMES_HOME%\node on Windows using staging-first swap.
- Heal is deferred (None) when the live tree is in use so callers do not record the once-per-process attempt.

## Concepts
- Windows managed Node
- staging-first swap
- self-healing runtime

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 4 · Confidence: 1_
