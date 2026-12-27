---
type: Error
title: skill_manage write_file failed: missing file_content parameter
description: Tool called with 'content' key but skill expects 'file_content'
resource: agentmemory://observation/obs_mt9ujwyj_e344f9429a61
tags: ["skill_manage parameter mismatch", "file write", "TurboQuant MLX multi-model wiring", "error"]
timestamp: 2026-08-26T08:43:31.095235+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 2
confidence: 1
---
# Summary

The skill_manage tool was invoked to write multi-model TurboQuant wiring documentation to references/multi-model-wiring.md, but the call failed because the input used the key "content" while the skill requires "file_content". No file was written; the parameter name mismatch must be corrected before retrying.

## Facts
- Tool: skill_manage, action: write_file
- Error: "file_content is required for 'write_file'", success: false
- Input used key "content" instead of expected "file_content"
- Target file path: references/multi-model-wiring.md
- Content was multi-model TurboQuant wiring documentation for 32 GB Mac

## Concepts
- skill_manage parameter mismatch
- file write
- TurboQuant MLX multi-model wiring

## Files
- `references/multi-model-wiring.md`

_Importance: 2 · Confidence: 1_
