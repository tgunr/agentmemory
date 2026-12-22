---
type: CommandRun
title: Grep context/token references in appChrome.tsx
description: UI TUI component context bar implementation details
resource: agentmemory://observation/obs_mvw8c848_cc66c70a26ba
tags: ["context bar", "terminal UI TUI", "token usage display", "compact context mode", "commandrun"]
timestamp: 2026-10-31T09:59:47.476215+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

Searched src/components/appChrome.tsx for context/token/ctx references to understand how the context bar and token usage are rendered in the terminal UI. Found the full context bar implementation including color computation, compact/collapsed modes, width fitting logic, and the pinned essentials section where model and context are protected from shrinking.

## Facts
- ctxBarColor function at line 212 computes bar color from context percentage and theme
- ctxBar function at line 304 renders the context bar visualization
- Lines 562-564: usage.context_percent, usage.context_estimated (tilde marker), and bar color derivation
- Lines 573-578: ctxLabel logic uses compactNumber for token counts, collapses to bare count on narrow terminals
- Line 584: bar rendering gated by !segs.compactCtx and usage.context_max and ok('context_pct')
- Lines 760-788: model + context are pinned essentials that never shrink and always remain visible
- Line 788: context percentage displayed with color from barColor

## Concepts
- context bar
- terminal UI TUI
- token usage display
- compact context mode

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
