---
type: Error
title: Memory batch edit rejected: exceeds 4,096 char limit by 132 chars
description: post_tool_call hook, memory tool target, task local-825348b6...
resource: agentmemory://observation/obs_mxw05egr_4842cde88006
tags: ["memory compaction", "batch all-or-nothing", "PYTHONPATH venv isolation", "auxiliary.compression.context_length", "error"]
timestamp: 2026-12-20T15:29:56.859958+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A memory compaction batch containing one patch and one add operation was rejected because the resulting memory would exceed the 4,096 character limit by 132 chars. The batch is all-or-nothing, so neither change was applied. The user must free space by removing or shortening other stale entries before retrying.

## Facts
- Tool: memory, target: memory, duration_ms: 7, status: error, is_error: true
- Current memory usage: 4,085/4,096 chars; proposed operations would reach 4,228 chars, exceeding limit by 132 chars
- Batch is all-or-nothing; no operations were applied
- Operation 1 (patch): replaces compaction summary about fast-jev JEV trigger capped by auxiliary.compression.context_length, summary engine google/gemini-3.6-flash on 1M windows, kilo-auto/small 262K
- Operation 2 (add): adds note about agent shell exporting PYTHONPATH=<Hermes py3.14 venv site-packages> breaking other venvs via `open`; fix with `env -u PYTHONPATH -u VIRTUAL_ENV -u CONDA_PREFIX open ...`
- task_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
- tool_call_id: call_d20c9f0fc4c0

## Concepts
- memory compaction
- batch all-or-nothing
- PYTHONPATH venv isolation
- auxiliary.compression.context_length

## Files
- `memory`

_Importance: 5 · Confidence: 1_
