---
type: decision
title: Update hermes-workspace-context documentation
description: Refining workspace management and UI deletion guidelines
resource: agentmemory://observation/obs_mxmwxmo0_b0b95b84bea3
tags: ["workspace management", "leveldb", "UI-driven configuration", "data corruption prevention", "decision"]
timestamp: 2026-12-14T06:49:59.808434+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent updated the hermes-workspace-context skill to provide clearer instructions on workspace management. It specifically warns against manual file editing and provides technical guidance on how to safely interact with the underlying leveldb storage.

## Facts
- Deleted sections in the app (via hover menu or right-click) require no confirmation; members revert to Unassigned and an Undo toast is shown.
- Editing `workspaces.json` manually is ineffective for the Desktop app; users must use Settings > Workspaces UI.
- Directly editing leveldb risks corruption; UI is the preferred method.
- Plugin keys in leveldb are prefixed with `hermes.plugin.<id>.` and interleaved with binary data.
- Searching `~/Library/Application Support` can hang due to deep caches like `Code Cache` or `GPUCache`; search should be scoped to the `leveldb` directory.

## Concepts
- workspace management
- leveldb
- UI-driven configuration
- data corruption prevention

_Importance: 5 · Confidence: 1_
