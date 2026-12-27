---
type: Search
title: Found its_make_prism implementation in TriangleMesh.cpp
description: grep result from /tmp/PS/src/slic3r-biz-algorithms/src/Slic3r/Biz/Algorithms/TriangleMesh.cpp
resource: agentmemory://observation/obs_mupp2bgx_55b97fb1bca0
tags: ["triangle mesh generation", "prism geometry", "indexed_triangle_set", "Slic3r Biz Algorithms", "search"]
timestamp: 2026-10-01T15:33:53.165711+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

Searched the Slic3r Biz algorithms source for its_make_prism and retrieved its implementation, which constructs an indexed triangle set representing a prism from width, length, and height parameters. This establishes the existing mesh-generation pattern in TriangleMesh.cpp for reference.

## Facts
- Function its_make_prism defined at line 828 of TriangleMesh.cpp
- Signature: indexed_triangle_set its_make_prism(float width, float length, float height)
- Builds a prism mesh with two upward-facing triangles; vertices at ±x, ±y on z=0 and apex at z=height
- Triangle indices include sides {0,1,2},{4,3,5}; roof {1,4,2},{2,4,5},{0,2,5},{0,5,3}; bottom {3,4,1},{3,1,0}
- Adjacent function its_make_cylinder starts at line 850
- Command exited with code 0; output truncated at line 845 by head -40

## Concepts
- triangle mesh generation
- prism geometry
- indexed_triangle_set
- Slic3r Biz Algorithms

## Files
- `/tmp/PS/src/slic3r-biz-algorithms/src/Slic3r/Biz/Algorithms/TriangleMesh.cpp`

_Importance: 3 · Confidence: 1_
