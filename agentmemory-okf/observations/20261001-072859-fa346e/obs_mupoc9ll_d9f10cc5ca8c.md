---
type: CommandRun
title: grep for gcodes references in libslic3r C++ sources
description: Searched src/libslic3r for gcodes matching placeholder/process/apply/extra
resource: agentmemory://observation/obs_mupoc9ll_d9f10cc5ca8c
tags: ["custom gcodes", "placeholder gcodes", "tool change detection", "libslic3r", "commandrun"]
timestamp: 2026-10-01T15:13:37.685766+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A code search located gcodes-related logic in Slic3r's libslic3r library. PrintApply.cpp contains custom_per_printz_gcodes_tool_changes_differ used to detect tool-change gcodes differences between print objects, while WipeTower.cpp has a comment about using placeholders for custom gcodes placement. This helps understand where custom/placeholder gcodes are processed in the slicer pipeline.

## Facts
- Command ran in /tmp/PS, grep -rn "gcodes" src/libslic3r --include=*.cpp filtered by placeholder|process|apply|extra, head -20
- PrintApply.cpp line 124 defines static bool custom_per_printz_gcodes_tool_changes_differ
- PrintApply.cpp lines 838-853 compare current->gcodes and next->gcodes using custom_per_printz_gcodes_tool_changes_differ
- WipeTower.cpp line 1153 comment: placeholders for custom gcodes
- Exit code 0, no errors

## Concepts
- custom gcodes
- placeholder gcodes
- tool change detection
- libslic3r

## Files
- `src/libslic3r/src/libslic3r/PrintApply.cpp`
- `src/libslic3r/src/libslic3r/GCode/WipeTower.cpp`

_Importance: 5 · Confidence: 1_
