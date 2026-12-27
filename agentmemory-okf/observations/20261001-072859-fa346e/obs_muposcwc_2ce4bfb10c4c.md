---
type: file_edit
title: Fix test assertion to detect literal doubled percent signs
description: test_geometry.lua — "no stray doubled percent" check
resource: agentmemory://observation/obs_muposcwc_2ce4bfb10c4c
tags: ["Lua string.find plain vs pattern mode", "test assertion correctness", "file_edit"]
timestamp: 2026-10-01T15:26:08.458303+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

The test assertion was corrected to actually detect a literal doubled percent (%%) in output. The previous version used Lua pattern matching where %% collapses to a single %, meaning it could flag legitimate single percent signs. The fix uses plain-text mode (third arg true) so the check only triggers on an actual %% sequence.

## Facts
- File edited: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua
- Old assertion: check("no stray format verbs", not lc:find("%%"), "found %% in output")
- New assertion: check("no stray doubled percent", not lc:find("%%", 1, true), "found a literal %% in output")
- Lua string.find with pattern mode interprets %% as a single literal %, so the old check matched any single percent, not doubled percent
- Adding third argument true enables plain text search, matching the literal two-character sequence %%

## Concepts
- Lua string.find plain vs pattern mode
- test assertion correctness

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/test_geometry.lua`

_Importance: 4 · Confidence: 1_
