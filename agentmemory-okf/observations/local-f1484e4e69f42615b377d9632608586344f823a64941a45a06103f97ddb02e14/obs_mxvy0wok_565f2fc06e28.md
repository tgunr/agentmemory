---
type: FileRead
title: Read mem::import validation and limits in export-import.ts
description: Inspected lines 150-260 of agentmemory export/import TypeScript source
resource: agentmemory://observation/obs_mxvy0wok_565f2fc06e28
tags: ["agentmemory export/import", "mem::import SDK function", "schema validation", "version compatibility", "import strategy merge replace skip", "TypeScript SDK", "fileread"]
timestamp: 2026-12-20T14:30:27.954449+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The agent inspected the memory export/import TypeScript source to understand the mem::import validation rules and size limits. This reveals the supported export-version range and schema constraints for importing agentmemory data.

## Facts
- Read /Volumes/AI/agentmemory/src/functions/export-import.ts lines 150-260 using a terminal sed command via execute_code.
- Shows the sdk.registerFunction for "mem::import" accepting { exportData, strategy? } with strategy defaulting to "merge" and options merge/replace/skip.
- Import validates that exportData is an object with a string version, and supports versions 0.3.0 through 0.9.27 (listed set including 0.6.x, 0.7.x, 0.8.x, 0.9.x).
- Enforces limits: MAX_SESSIONS 10,000; MAX_MEMORIES 50,000; MAX_SUMMARIES 10,000; MAX_OBS_PER_SESSION 5,000; MAX_TOTAL_OBSERVATIONS 500,000; MAX_ACCESS_LOGS 50,000; MAX_OBS_BUCKETS 10,000.
- Validates sessions, memories, summaries are arrays and observations is an object whose values are arrays.

## Concepts
- agentmemory export/import
- mem::import SDK function
- schema validation
- version compatibility
- import strategy merge replace skip
- TypeScript SDK

## Files
- `/Volumes/AI/agentmemory/src/functions/export-import.ts`

_Importance: 4 · Confidence: 1_
