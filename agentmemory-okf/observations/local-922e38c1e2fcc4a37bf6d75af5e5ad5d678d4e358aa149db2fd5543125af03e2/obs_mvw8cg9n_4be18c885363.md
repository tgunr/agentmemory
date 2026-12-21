---
type: CommandRun
title: SessionUsagePayload context fields and UI context_max references
description: inspected events.py contract and grep context_max in ui-tui/src
resource: agentmemory://observation/obs_mvw8cg9n_4be18c885363
tags: ["SessionUsagePayload", "context window tracking", "TypeScript UI usage panel", "commandrun"]
timestamp: 2026-10-31T09:59:58.039516+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

Inspected the SessionUsagePayload contract in events.py which defines context tracking fields (context_tokens, context_length, config_context_length, context_source, compression_count), then grep'd ui-tui/src for context_max to find where the context window maximum is consumed by the UI for usage bar rendering in appChrome.tsx and usagePanel.ts, with gatewayTypes.ts declaring the type and tests asserting specific values like 262100.

## Facts
- SessionUsagePayload in tui_gateway/contracts/events.py includes context_tokens, context_length, config_context_length, context_source, compression_count alongside other token usage fields
- ui-tui/src/components/appChrome.tsx renders context_max in the usage bar around lines 575-584
- ui-tui/src/app/slash/usagePanel.ts references context_max for display logic at lines 14, 36, 42
- ui-tui/src/gatewayTypes.ts line 307 declares context_max?: number
- canonicalSessionControls.test.ts expects context_max 262100; appChromeBlockedTimers.test.tsx uses 200_000

## Concepts
- SessionUsagePayload
- context window tracking
- TypeScript UI usage panel

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/usagePanel.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/gatewayTypes.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/canonicalSessionControls.test.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/appChromeBlockedTimers.test.tsx`

_Importance: 4 · Confidence: 1_
