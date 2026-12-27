---
type: discovery
title: Repo state: two imgtagplus checkouts on different branches
description: Inspection of both DXF imgtagplus directories
resource: agentmemory://observation/obs_mupzbaf4_513be0d5fd5f
tags: ["git branch inspection", "repository comparison", "discovery"]
timestamp: 2026-10-01T20:20:47.869716+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Compared the two local checkouts to understand which to use for work. The fork is on feature/classification and carries the taxonomy/category work plus a virtualenv, while the original main checkout lacks .venv and CATEGORY files. This indicates active development is happening in imgtagplus-fork.

## Facts
- /Users/davec/Desktop/DXF/imgtagplus is on branch main with many modified files (build/lib copies, docs, README/SPEC/CHANGELOG)
- /Users/davec/Desktop/DXF/imgtagplus-fork is on branch feature/classification with modified files including imgtagplus/cli.py, server.py, static assets, tui.py, tests
- Only imgtagplus-fork contains CATEGORY_CONFIG.yaml and CATEGORY_TAXONOMY.md
- Only imgtagplus-fork has a .venv directory; imgtagplus has no .venv
- imgtagplus-fork has tests/test_converter.py which imgtagplus lacks
- imgtagplus has tests/test_server_origin.py, test_profiler.py; fork has test_profiler.py and test_converter.py

## Concepts
- git branch inspection
- repository comparison

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 4 · Confidence: 1_
