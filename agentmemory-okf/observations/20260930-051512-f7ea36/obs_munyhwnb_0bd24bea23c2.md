---
type: FileRead
title: Inspect left chrome status bar rendering in appChrome.tsx
description: ~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx lines 720-860
resource: agentmemory://observation/obs_munyhwnb_0bd24bea23c2
tags: ["React TUI flexbox layout", "Conditional rendering in TSX", "Status bar chrome component", "truncate-end text wrapping", "fileread"]
timestamp: 2026-09-30T10:22:24.643875+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

The agent read lines 720-860 of appChrome.tsx to inspect the left chrome/status bar rendering logic in the Hermes TUI. The JSX shows a flexbox status bar with multiple visibility-gated indicators where the notice box is the only shrinkable element, designed to yield and ellipsize before pinned model and context text is clipped.

## Facts
- File path: ~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx
- Lines 720-860 render the left-side app chrome status bar using nested Box and Text components
- Layout uses flexDirection="row" with flexShrink=0 for pinned essentials and flexShrink=1 for the shrinkable notice slot
- Conditional indicators include battery, FaceTicker busy state, notice, dev credits, model text, context label, focus, progress bar, session duration, idle time, compressions count, and cache hit percentage
- Notice slot uses overflow="hidden" and wrap="truncate-end" so it ellipsizes before pinned model │ ctx content is clipped (R3-M7 design)
- Cache hit color thresholds: 70 or higher uses statusGood, 40 or higher uses statusWarn, otherwise muted
- Compressions color thresholds: 10 or higher uses error, 5 or higher uses warn, otherwise muted
- DEV_CREDITS_MODE constant controls display of dev credits warning text

## Concepts
- React TUI flexbox layout
- Conditional rendering in TSX
- Status bar chrome component
- truncate-end text wrapping

## Files
- `~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 4 · Confidence: 1_
