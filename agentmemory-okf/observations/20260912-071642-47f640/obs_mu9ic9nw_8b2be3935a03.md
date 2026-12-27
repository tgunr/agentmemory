---
type: discovery
title: Usage interface and provider field in gateway contract
description: Inspected apps/shared/src/gateway-contract.generated.ts for provider usage and Usage interface definition
resource: agentmemory://observation/obs_mu9ic9nw_8b2be3935a03
tags: ["TypeScript interface", "gateway contract", "Usage interface", "provider field", "discovery"]
timestamp: 2026-09-20T07:41:21.256243+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Searched the generated gateway contract TypeScript file for provider field occurrences and the Usage interface definition. Found provider as an optional nullable string in multiple locations and documented the full Usage interface schema which tracks token usage, costs, caching, and subagent metrics.

## Facts
- File: apps/shared/src/gateway-contract.generated.ts
- provider?: string | null appears at lines 400, 420, and 530
- Line 524 comment documents provider/model/providers as payloads for the "provider" getter type
- export interface Usage defined at line 613 with fields: model, input, output, reasoning, prompt, completion, total, calls, compressions, context_used, context_max, context_percent, context_source, context_estimated, cache_hit_pct, cache_read, cache_write, avg_latency_s, avg_tps, active_subagents, dev_credits_spent_micros, cost_usd, cost_status
- Usage interface includes index signature [key: string]: unknown
- Command exit code: 0

## Concepts
- TypeScript interface
- gateway contract
- Usage interface
- provider field

## Files
- `apps/shared/src/gateway-contract.generated.ts`

_Importance: 3 · Confidence: 1_
