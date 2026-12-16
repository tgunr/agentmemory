---
type: CommandRun
title: Inspect gateway contract and TUI status tests
description: Examining Usage interface and AppChrome status rule tests
resource: agentmemory://observation/obs_munyj4nq_2cf27fb56ae0
tags: ["telemetry schema", "TypeScript interfaces", "cache hit metrics", "status bar segments", "commandrun"]
timestamp: 2026-09-30T10:23:21.683896+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

The agent inspected the generated gateway contract to understand the telemetry schema and searched the UI test suite to identify how status bar segments and cache metrics are validated in the TUI.

## Facts
- The Usage interface in gateway-contract.generated.ts includes extensive telemetry fields: model, input, output, reasoning, prompt, completion, total, calls, compressions, context metrics, cache metrics, and cost metrics.
- McpServerStatus interface tracks name, status, and tool count.
- SetupStatusResult tracks provider configuration, readiness, and tier information.
- ui-tui/src/__tests__/appChromeStatusRule.test.tsx tests `cache_hit_pct` and `statusBarFields` (including 'model', 'context_pct', 'cache_hit').

## Concepts
- telemetry schema
- TypeScript interfaces
- cache hit metrics
- status bar segments

## Files
- `apps/shared/src/gateway-contract.generated.ts`
- `ui-tui/src/__tests__/appChromeStatusRule.test.tsx`

_Importance: 4 · Confidence: 1_
