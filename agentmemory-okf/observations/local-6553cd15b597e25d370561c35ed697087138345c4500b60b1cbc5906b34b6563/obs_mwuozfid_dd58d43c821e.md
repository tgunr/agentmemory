---
type: FileRead
title: Read methods_projects.py
description: Examining project tree construction logic
resource: agentmemory://observation/obs_mwuozfid_dd58d43c821e
tags: ["project tree construction", "Git root warming", "module registration pattern", "directory existence caching", "fileread"]
timestamp: 2026-11-24T12:49:53.989684+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 3
confidence: 1
---
# Summary

The agent read a portion of `methods_projects.py` to understand how the project tree is built and how Git roots are warmed up. This reveals the dependency on `project_tree.build_tree` and the caching mechanism for directory existence.

## Facts
- The file contains a function `_build_project_tree` which aggregates sessions, projects, and discovered roots.
- `_build_project_tree` uses `git_probe.warm_roots` to pre-populate paths from projects and discovered roots.
- The tree construction involves `project_tree.build_tree` with parameters for hydration and junk root detection.
- A `register` function is used to bind module helpers to a server, skipping underscore-prefixed members.

## Concepts
- project tree construction
- Git root warming
- module registration pattern
- directory existence caching

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_projects.py`

_Importance: 3 · Confidence: 1_
