---
type: file_edit
title: Fix layer_marker modulo string generation in macros.lua
description: com.davec.multiboard/lib/macros.lua
resource: agentmemory://observation/obs_mupopa67_cc7a50523225
tags: ["Lua string formatting", "PrusaSlicer macro", "modulo condition", "file_edit"]
timestamp: 2026-10-01T15:23:44.955230+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

M.layer_marker now constructs its layer marker macro string through concatenation instead of string.format, ensuring a single literal '%' reaches the PrusaSlicer macro parser rather than being consumed by format-string percent handling.

## Facts
- Function M.layer_marker(every) in /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua was changed
- Old implementation used string.format with "{if layer_num %%%% %d == 0};MB {layer_num} {layer_z}{endif}"
- New implementation builds the string via concatenation: "{if layer_num % " .. tostring(every) .. " == 0};MB {layer_num} {layer_z}{endif}"
- Reason: avoid string.format collapsing percent signs so a literal single '%' reaches the macro parser
- every is floored via math.floor(tonumber(every) or 10); returns nil if every < 1

## Concepts
- Lua string formatting
- PrusaSlicer macro
- modulo condition

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/macros.lua`

_Importance: 5 · Confidence: 1_
