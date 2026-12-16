---
type: Search
title: Analyze usage data structures and status bar normalization
description: Investigating how usage metrics and status bar fields are handled in the TUI
resource: agentmemory://observation/obs_munyj2rf_559f18c17f1e
tags: ["TypeScript interfaces", "Token usage metrics", "Data normalization", "Status bar implementation", "Gateway contracts", "search"]
timestamp: 2026-09-30T10:23:19.225350+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

The user performed a multi-file grep to trace the lifecycle of "usage" data and status bar configuration. This identifies the connection between the backend-generated gateway contracts and the TUI component rendering logic in appChrome.tsx.

## Facts
- ui-tui/src/components/appChrome.tsx uses a `usage` object to render context and total token metrics (e.g., usage.context_used, usage.total).
- apps/shared/src/gateway-contract.generated.ts defines core interfaces: UsageModel, UsageBar, Usage, and SessionUsagePayload.
- ui-tui/src/app/useConfigSync.ts contains `normalizeStatusBarFields` which converts raw status bar fields into a cleaned Set of lowercase strings.
- Status bar field mapping includes `statusBarFields`, `streaming`, and `timestamps`.

## Concepts
- TypeScript interfaces
- Token usage metrics
- Data normalization
- Status bar implementation
- Gateway contracts

## Files
- `ui-tui/src/components/appChrome.tsx`
- `ui-tui/src/gatewayTypes.ts`
- `apps/shared/src/gateway-contract.generated.ts`
- `ui-tui/src/app/useConfigSync.ts`

_Importance: 5 · Confidence: 1_
