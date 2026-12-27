---
type: CommandRun
title: Extracted its_make_frustum_dowel implementation from TriangleMesh.cpp
description: git sparse-checkout and grep in /tmp/PS
resource: agentmemory://observation/obs_mupp14mt_a45a277c333b
tags: ["C++ mesh generation", "frustum dowel geometry", "indexed triangle set", "Slic3r Biz Algorithms", "commandrun"]
timestamp: 2026-10-01T15:32:57.649589+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to sparsely checkout the slic3r-biz-algorithms directory and extract the its_make_frustum_dowel function from TriangleMesh.cpp. The function generates an indexed triangle set representing a frustum dowel with two stacks, computing vertices via spherical coordinates and building triangle facets between stack rings. The output was cut off before the facet construction completed.

## Facts
- Function signature: indexed_triangle_set its_make_frustum_dowel(double radius, double h, int sectorCount) at line 1116
- File path: src/slic3r-biz-algorithms/src/Slic3r/Biz/Algorithms/TriangleMesh.cpp
- Uses stackCount = 2, sectorStep = 2*M_PI/sectorCount, stackStep = M_PI/stackCount
- Vertices generated from stackAngle pi/2 down to -pi/2; special handling for i == 0 or i == stackCount poles
- Facets reserve 2 * (stackCount - 1) * sectorCount triangles; triangle fan indexing between stacks k1 and k2
- Command exit code 0; output truncated at line 1151

## Concepts
- C++ mesh generation
- frustum dowel geometry
- indexed triangle set
- Slic3r Biz Algorithms

## Files
- `src/slic3r-biz-algorithms/src/Slic3r/Biz/Algorithms/TriangleMesh.cpp`

_Importance: 5 · Confidence: 1_
