---
type: file_edit
title: Fix default mesh assertions in test_plugin.lua
description: Corrected mock argument mapping and size/thickness checks
resource: agentmemory://observation/obs_muprsbdt_8fc0deae20b1
tags: ["Lua tests", "Multiboard", "mesh defaults", "facet angle", "file_edit"]
timestamp: 2026-10-01T16:50:05.342495+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The test assertions were aligned with the mock mesh argument order, where a is radius, b is height/thickness, and c is facet angle. The size guard now targets the circumradius, the thickness guard expects 3mm, and an additional derived check verifies the 40mm square flat-to-flat dimension.

## Facts
- Patched /Users/davec/src/prusaslicer-plugins/mb-tests/test_plugin.lua
- Size guard now checks def.mesh.a (radius) is below 40mm instead of def.mesh.b
- Thickness check now expects def.mesh.b to equal 3mm
- Added derived flat-to-flat check using 2 * radius * cos(pi/4) against 40mm
- Clarified mock new_mesh(kind, a, b, c) receives radius, height, and facet angle

## Concepts
- Lua tests
- Multiboard
- mesh defaults
- facet angle

## Files
- `/Users/davec/src/prusaslicer-plugins/mb-tests/test_plugin.lua`

_Importance: 5 · Confidence: 1_
