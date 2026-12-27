---
type: Search
title: Grep test_plugin.lua for octagon/sides/hole-dia constants
description: mb-tests Lua test suite for PrusaSlicer plugin
resource: agentmemory://observation/obs_muprrt5r_71e91fa4b204
tags: ["Lua unit tests", "octagon geometry", "mesh face angle", "search"]
timestamp: 2026-10-01T16:49:41.724935+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 2
confidence: 1
---
# Summary

Searched test_plugin.lua for numeric constants and geometry-related terms to locate relevant test assertions. Found the octagon face-angle check (45 degrees) and sides edge-case tests (0 and 1).

## Facts
- Line 168-169: check that def.mesh.c == 45 (octagon face angle = 360/8)
- Line 216: test case { label = "sides=0", sides = 0 }
- Line 217: test case { label = "sides=1", sides = 1 }
- Working directory /Users/davec/src/prusaslicer-plugins/mb-tests

## Concepts
- Lua unit tests
- octagon geometry
- mesh face angle

## Files
- `/Users/davec/src/prusaslicer-plugins/mb-tests/test_plugin.lua`

_Importance: 2 · Confidence: 1_
