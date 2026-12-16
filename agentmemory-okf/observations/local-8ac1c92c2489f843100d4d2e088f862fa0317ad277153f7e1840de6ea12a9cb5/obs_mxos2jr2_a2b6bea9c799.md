---
type: Search
title: Search for resource paths and user directory patterns
description: Grep for 'sources' and user-specific directory paths in the repository
resource: agentmemory://observation/obs_mxos2jr2_a2b6bea9c799
tags: ["resource bundling", "path management", "hardcoded paths", "search"]
timestamp: 2026-12-15T14:09:23.582667+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 4
confidence: 1
---
# Summary

The user searched for how resources are handled and where user-specific paths are used in the codebase. This identifies the resource bundling mechanism and highlights potential issues with hardcoded home directory paths in technical specifications.

## Facts
- Found references to resource bundling in `script/prepare_bundled_resources` and `script/test_factory_files_skill.py`.
- `script/prepare_bundled_resources` uses `$REPO_ROOT/resources` as the source directory.
- Detected hardcoded or user-path patterns like `/Volumes`, `~/worktrees`, and `~/workspace/` in technical specs and application code.
- `specs/liliwilson/REMOTE-1247/TECH.md` notes a requirement to avoid hardcoding `~/workspace/` for project trust keys.

## Concepts
- resource bundling
- path management
- hardcoded paths

## Files
- `script/prepare_bundled_resources`
- `script/test_factory_files_skill.py`
- `specs/liliwilson/REMOTE-1247/TECH.md`
- `app/src/autoupdate/mac.rs`

_Importance: 4 · Confidence: 1_
