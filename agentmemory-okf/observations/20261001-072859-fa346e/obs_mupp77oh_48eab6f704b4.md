---
type: file_edit
title: Change negative control rotation offset from 45 to 10 degrees in test_rotation.lua
description: tools/test_rotation.lua patch
resource: agentmemory://observation/obs_mupp77oh_48eab6f704b4
tags: ["Lua unit testing", "negative control test", "rotation offset", "regular polygon symmetry", "file_edit"]
timestamp: 2026-10-01T15:37:41.534322+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A patch modified the negative control test in test_rotation.lua, changing the rotation offset from 45 degrees to 10 degrees. The 45-degree offset was invalid as a negative control because it maps a regular octagon onto itself (360/8 = 45), making it impossible for the test to fail. The new 10-degree offset is a non-multiple of the angular step, ensuring the test can correctly detect mismatches.

## Facts
- Path: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_rotation.lua
- Negative control offset changed from rot + 45 to rot + 10
- Reason: 45 degrees is a whole step on an octagon (360/8), so rotating by it maps the n-gon onto itself and the test could not fail
- 10 degrees is a non-multiple of 360/sides, ensuring the negative control can properly detect mismatches
- Comments and print messages updated to reference the 10 deg offset
- success: true; lint skipped (no linter for .lua files)

## Concepts
- Lua unit testing
- negative control test
- rotation offset
- regular polygon symmetry

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_rotation.lua`

_Importance: 4 · Confidence: 1_
