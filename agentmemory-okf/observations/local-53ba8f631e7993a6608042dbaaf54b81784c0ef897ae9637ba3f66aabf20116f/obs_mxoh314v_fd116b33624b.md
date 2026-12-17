---
type: CommandRun
title: List uv cache directories
description: Inspecting contents of ~/.cache/uv
resource: agentmemory://observation/obs_mxoh314v_fd116b33624b
tags: ["uv package manager", "package cache", "python dependency management", "commandrun"]
timestamp: 2026-12-15T09:01:50.335743+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 2
confidence: 1
---
# Summary

The user inspected the contents of the uv cache directory to understand the storage structure and versioning of cached assets. This provides insight into the local package management environment.

## Facts
- The command 'ls -1 ~/.cache/uv' was executed successfully with exit code 0.
- Cache directories include archive-v0, builds-v0, environments-v2, git-v0, interpreter-v4, sdists, simple, and wheels.
- Multiple versions of 'simple' and 'wheels' are present in the cache.

## Concepts
- uv package manager
- package cache
- python dependency management

## Files
- `~/.cache/uv`

_Importance: 2 · Confidence: 1_
