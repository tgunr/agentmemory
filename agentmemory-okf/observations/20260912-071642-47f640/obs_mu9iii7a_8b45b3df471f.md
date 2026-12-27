---
type: file_edit
title: Added provider usage readout to appChrome.tsx
description: UI TUI component gains paid-provider balance display between TPS and voice readouts
resource: agentmemory://observation/obs_mu9iii7a_8b45b3df471f
tags: ["provider usage readout", "tail-budgeted UI segments", "usage.provider_usage", "cron collector feed", "file_edit"]
timestamp: 2026-09-20T07:46:12.258949+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A provider usage readout was inserted into the Hermes UI TUI appChrome component, positioned between the existing TPS and voice readouts. It reads usage.provider_usage from the server (populated by the cron collector via tui_gateway/server.py _get_usage → _provider_usage_fields) and displays paid-provider balance info such as Kilo credits, tail-budgeted like other readouts and hidden for non-matching/free sessions.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx via patch tool
- Inserted 9 new lines after the TPS readout block (lines ~634-642)
- New code reads usage.provider_usage (string) and builds providerUsageText conditionally
- Visibility gated by segs.providerUsage, ok('provider_usage'), non-empty text, and fits() budget check
- Server attaches usage.provider_usage only when session provider matches the cron collector feed; free/local sessions self-hide
- Patch succeeded; lint skipped (no linter for .tsx files)

## Concepts
- provider usage readout
- tail-budgeted UI segments
- usage.provider_usage
- cron collector feed

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
