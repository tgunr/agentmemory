---
type: file_edit
title: Fix test assertion for ngon_points return count
description: tools/test_geometry.lua
resource: agentmemory://observation/obs_mupopgpd_b344044ad3e5
tags: ["Lua length operator", "test assertion fix", "ngon_points", "file_edit"]
timestamp: 2026-10-01T15:23:53.422103+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A test assertion in test_geometry.lua was corrected to use the Lua length operator (#) instead of select(1, ...) to verify that geo.ngon_points(4, 10) returns 4 points for a square. This reflects the actual return type being a table/array rather than multiple return values.

## Facts
- Changed assertion from select(1, geo.ngon_points(4, 10)) == 4 to #(geo.ngon_points(4, 10)) == 4
- Test name updated from "square works" to "square returns 4 points"
- File: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua

## Concepts
- Lua length operator
- test assertion fix
- ngon_points

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua`

_Importance: 4 · Confidence: 1_
