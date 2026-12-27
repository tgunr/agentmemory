---
type: CommandRun
title: Inspected usage rendering in appChrome.tsx TUI component
description: Searched ui-tui/src/components/appChrome.tsx for usage. references and bottom bar function declarations
resource: agentmemory://observation/obs_mu9i48es_75ffc6ad6de7
tags: ["TUI bottom bar usage rendering", "context token percentage bar", "compactNumber formatting", "commandrun"]
timestamp: 2026-09-20T07:35:06.384675+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The command examined how the TUI bottom bar composes usage statistics in appChrome.tsx. It found usage. references for context percent, estimated context, context max/used, total tokens, compressions count, and dev credits spent micros. The separate search for exported bottom bar component functions found none, suggesting the component may be structured differently or the functions are named otherwise.

## Facts
- File inspected: ui-tui/src/components/appChrome.tsx
- Line 513-514: usage.context_percent and usage.context_estimated drive context mark (~)
- Lines 526-531: usage.context_max, usage.context_used, usage.total render token counts with compactNumber
- Line 535: usage.context_max gates ctxBar(context_pct) context percentage bar
- Line 597: usage.compressions defaults to 0 when not a number
- Line 604: usage.dev_credits_spent_micros is read as a number
- Second grep for AppChrome/StatusBar/BottomBar function declarations returned no matches

## Concepts
- TUI bottom bar usage rendering
- context token percentage bar
- compactNumber formatting

## Files
- `ui-tui/src/components/appChrome.tsx`

_Importance: 4 · Confidence: 1_
