---
type: file_edit
title: Patch SKILL.md search verify instructions in okf-agentmemory-index skill
description: skill_manage patch added agentmemory search response shape details
resource: agentmemory://observation/obs_mti72r2g_0b78d5ab057a
tags: ["skill_manage patch", "agentmemory search response shape", "SKILL.md documentation", "file_edit"]
timestamp: 2026-09-01T04:56:14.725642+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 5
confidence: 1
---
# Summary

A documentation patch was applied to the okf-agentmemory-index skill's SKILL.md, extending the write-verify instructions for POST /agentmemory/search. The update clarifies that matched hit text resides in results[].observation.facts[] rather than results[].content/.text, and warns that querying the wrong field produces empty output that can be mistaken for an import failure, pointing to references/am-search-response-shape.md for the correct pattern.

## Facts
- Patched SKILL.md in skill 'okf-agentmemory-index' with 1 replacement via skill_manage
- Added guidance: hit text lives in results[].observation.facts[] — NOT results[].content or .text
- Warns that wrong-field verify scripts print empty output resembling a failed import
- References references/am-search-response-shape.md for reliable verify pattern

## Concepts
- skill_manage patch
- agentmemory search response shape
- SKILL.md documentation

## Files
- `okf-agentmemory-index/SKILL.md`
- `references/am-search-response-shape.md`

_Importance: 5 · Confidence: 1_
