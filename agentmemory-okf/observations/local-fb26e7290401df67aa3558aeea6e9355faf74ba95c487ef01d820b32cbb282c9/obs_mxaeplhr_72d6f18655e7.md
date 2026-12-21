---
type: Error
title: skill_manage patch on hermes-desktop failed: old_string not found
description: Tool call call-f9f19c85-9f23-4763-982a-716e47d3adcc, task f57eac40-42b3-47e1-9757-dec922978cb7
resource: agentmemory://observation/obs_mxaeplhr_72d6f18655e7
tags: ["string replacement / patch", "edit conflict", "file editing", "error"]
timestamp: 2026-12-05T12:46:37.839602+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 4
confidence: 1
---
# Summary

A skill_manage patch operation attempted to insert a new bullet about narrowing the status-bar projects popup to the current profile into hermes-desktop, but failed because the old_string did not match any content in the target file. The engine suggested alternative text sections near lines 206-213 and 368-260, and the entire batch was rolled back. This indicates a string mismatch or stale edit target in the patch operation.

## Facts
- Tool: skill_manage, action: patch, target: hermes-desktop
- Error: Could not find a match for old_string in the file
- Duration: 175 ms, status: error, is_error: true
- old_string referenced project chip/tree reading /api/profiles/projects/tree
- Suggested alternate sections at lines 206-213 and 368-260 of the file
- Batch aborted, all touched skills rolled back

## Concepts
- string replacement / patch
- edit conflict
- file editing

## Files
- `hermes-desktop`

_Importance: 4 · Confidence: 1_
