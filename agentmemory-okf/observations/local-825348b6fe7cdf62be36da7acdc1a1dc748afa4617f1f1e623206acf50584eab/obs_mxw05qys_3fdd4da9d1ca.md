---
type: CommandRun
title: Memory batch write rejected: exceeds 4,096 char limit
description: post_tool_call hook, memory tool, all-or-nothing batch failed
resource: agentmemory://observation/obs_mxw05qys_3fdd4da9d1ca
tags: ["memory compression", "all-or-nothing batch", "context length limit", "commandrun"]
timestamp: 2026-12-20T15:30:13.060195+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A memory compaction batch containing two patches and one add was rejected because it would push memory usage from 4,085 to 4,108 characters over the 4,096 char hard limit. Since the batch is all-or-nothing, none of the three operations were applied. The user must remove or shorten other stale entries to free at least 12 characters before retrying.

## Facts
- Tool: memory, 3 operations (2 patches, 1 add) in a single batch
- Current memory usage: 4,085/4,096 chars
- Proposed usage would be 4,108/4,096 chars, exceeding limit by 12 chars
- Error: batch is all-or-nothing, no operations were applied
- task_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
- duration_ms: 8

## Concepts
- memory compression
- all-or-nothing batch
- context length limit

## Files
- `memory`

_Importance: 4 · Confidence: 1_
