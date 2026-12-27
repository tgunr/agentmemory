---
type: FileRead
title: Read status bar rendering logic in appChrome.tsx
description: Lines 495-660 of ui-tui/src/components/appChrome.tsx in hermes-agent
resource: agentmemory://observation/obs_mu9i4bmc_1feaa0232dd7
tags: ["terminal UI status bar", "React component", "progressive disclosure layout", "TypeScript", "fileread"]
timestamp: 2026-09-20T07:35:10.545505+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Read the status bar rendering logic from the Hermes TUI appChrome component. The code shows how the terminal UI lays out a status rule with pinned essential segments (battery, indicator, model, context) and progressively discloses lower-priority tail segments based on available terminal width. Idle notices can temporarily replace the busy indicator slot.

## Facts
- Command read lines 495-660 of ui-tui/src/components/appChrome.tsx via sed
- Component receives StatusRuleProps including statusBarFields, statusColor, model, usage, battery, notice, and indicatorStyle
- Code computes context percentage, token labels, and compact context display for narrow terminals
- Battery read-out is the first pinned status-bar element when available and enabled
- Credits notice replaces status slot only when idle; busy state shows FaceTicker with R1 render priority
- Layout uses progressive disclosure: essential segments (indicator, model, context) are pinned; tail segments (bar, duration, compressions, voice, session count, bg, cost) drop by priority when space is constrained
- Notice slot reserves bounded width (max 24 columns) and shrinks/truncates to avoid crushing model and context

## Concepts
- terminal UI status bar
- React component
- progressive disclosure layout
- TypeScript

## Files
- `~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
