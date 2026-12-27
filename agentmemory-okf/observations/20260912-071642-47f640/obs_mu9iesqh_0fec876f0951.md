---
type: FileRead
title: Status bar progressive disclosure and SpawnHud component
description: Reading ui-tui/src/components/appChrome.tsx lines 300-395
resource: agentmemory://observation/obs_mu9iesqh_0fec876f0951
tags: ["progressive disclosure UI", "React hooks", "subagent tree", "terminal UI (TUI)", "fileread"]
timestamp: 2026-09-20T07:43:19.286886+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Read lines 300-395 of appChrome.tsx revealing the status bar segment visibility logic and SpawnHud subagent delegation HUD. The status bar sheds lower-priority segments as terminal width narrows, while SpawnHud color-codes depth/concurrency pressure against configured caps. This is frontend TUI code for the Hermes agent interface.

## Facts
- StatusBarSegments interface defines visibility flags for bar, bg, cacheHit, compactCtx, compressions, duration, latency, subagents, tps, voice segments
- statusBarSegments(cols) applies progressive disclosure breakpoints: compactCtx <72, bar ≥72, duration ≥76, compressions ≥80, voice ≥84, bg ≥88, subagents ≥92, cacheHit ≥96, latency ≥104, tps ≥110 columns
- SpawnHud component renders subagent delegation HUD showing depth (dN/M) and concurrency (⚡N/cap+extra) with color escalation: muted, warn, or error based on depthRatio and concRatio
- SpawnHud uses useStore($delegationState) and useTurnSelector for subagent state, with buildSubagentTree and treeTotals helpers
- Concurrency metric uses widestLevel (max width by depth) rather than total activeCount to avoid over-warning in multi-orchestrator runs
- File path: ~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx

## Concepts
- progressive disclosure UI
- React hooks
- subagent tree
- terminal UI (TUI)

## Files
- `~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
