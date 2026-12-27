---
type: CommandRun
title: Failed search for frustum_dowel in PrusaSlicer repo
description: GitHub API returned 401 and both candidate file paths returned 404
resource: agentmemory://observation/obs_mupp0yoh_dbf6b6bf2f30
tags: ["GitHub code search API", "source code symbol lookup", "PrusaSlicer", "commandrun"]
timestamp: 2026-10-01T15:32:49.934463+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

Attempted to locate the function its_make_frustum_dowel in the PrusaSlicer repository via GitHub code search and direct raw file paths. The search API requires authentication, and neither candidate file exists at the guessed paths on the master branch, so the symbol location remains unresolved.

## Facts
- GitHub code search API returned HTTP 401 Requires authentication
- Path src/slic3r-alg/src/slic3r_alg_mesh.cpp returned 404 on master branch
- Path src/libslic3r/src/libslic3r/TriangleMesh.cpp returned 404 on master branch
- grep count for 'frustum_dowel' was 0 for both files
- Command exit code was 1

## Concepts
- GitHub code search API
- source code symbol lookup
- PrusaSlicer

## Files
- `/tmp/tm.cpp`

_Importance: 3 · Confidence: 1_
