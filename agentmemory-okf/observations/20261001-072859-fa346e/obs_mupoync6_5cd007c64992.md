---
type: CommandRun
title: Searched Lua API source for boolean/subtract/difference operations
description: Slic3r Lua C++ bindings in /tmp/PS
resource: agentmemory://observation/obs_mupoync6_5cd007c64992
tags: ["Lua API C++ bindings", "boolean geometry subtraction", "3D printing slicer API", "commandrun"]
timestamp: 2026-10-01T15:31:01.924438+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Ran a terminal grep across Slic3r Lua API C++ source to find boolean/subtract/difference-related functions and API docs. Found subtract geometry references in ProjectApi.cpp but no function entries in Plugin_API.md, suggesting the doc may use a different format or be incomplete.

## Facts
- Grep for boolean|subtract|difference|cut|make_difference|ensure_manifold in src/slic3r-shared/src/Slic3r/App/Lua/*.cpp
- ProjectApi.cpp:703 and :747 mention return types boolean|integer|number|string|table value
- ProjectApi.cpp:813 comment: "A volume used to subtract geometry from solid parts."
- grep for '^- function' or '^- api.' in /tmp/Plugin_API.md returned no results

## Concepts
- Lua API C++ bindings
- boolean geometry subtraction
- 3D printing slicer API

## Files
- `/tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`
- `/tmp/Plugin_API.md`

_Importance: 5 · Confidence: 1_
