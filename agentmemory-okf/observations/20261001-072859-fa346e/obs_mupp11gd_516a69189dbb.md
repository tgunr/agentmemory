---
type: CommandRun
title: Searched repository for mesh files and frustum_dowel references
description: Ran git log, git ls-files grep, and recursive grep in /tmp/PS
resource: agentmemory://observation/obs_mupp11gd_516a69189dbb
tags: ["mesh algorithms", "frustum_dowel", "git repository search", "commandrun"]
timestamp: 2026-10-01T15:32:53.530466+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

Executed a shell command to inspect the repository state and locate mesh algorithm files plus references to 'frustum_dowel'. The repo is at version 3.0.0-alpha12. Mesh sources live in biz-algorithms and biz-cgal-algorithms subdirectories, while frustum_dowel appears in ProjectApi.cpp and CutGizmo.cpp under slic3r-shared.

## Facts
- Current commit: 30ef591 Bumped up version to 3.0.0-alpha12
- Mesh-related files found via git ls-files under src/slic3r-biz-algorithms and src/slic3r-biz-cgal-algorithms
- 'frustum_dowel' found in ./src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp
- 'frustum_dowel' found in ./src/slic3r-shared/src/Slic3r/App/Plater/CutGizmo.cpp
- Command working directory reported as /private/tmp/PS

## Concepts
- mesh algorithms
- frustum_dowel
- git repository search

## Files
- `src/slic3r-biz-algorithms/include/Slic3r/Biz/Algorithms/AABBMesh.hpp`
- `src/slic3r-biz-algorithms/include/Slic3r/Biz/Algorithms/MeshSplitImpl.hpp`
- `src/slic3r-biz-algorithms/include/Slic3r/Biz/Algorithms/TriangleMesh.hpp`
- `src/slic3r-biz-algorithms/src/Slic3r/Biz/Algorithms/AABBMesh.cpp`
- `src/slic3r-biz-algorithms/src/Slic3r/Biz/Algorithms/TriangleMesh.cpp`
- `src/slic3r-biz-cgal-algorithms/include/Slic3r/Biz/CGAL/Algorithms/MeshBoolean.hpp`
- `src/slic3r-biz-cgal-algorithms/src/Slic3r/Biz/CGAL/Algorithms/MeshBoolean.cpp`
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`
- `src/slic3r-shared/src/Slic3r/App/Plater/CutGizmo.cpp`

_Importance: 3 · Confidence: 1_
