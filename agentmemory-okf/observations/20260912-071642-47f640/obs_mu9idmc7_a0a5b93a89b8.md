---
type: CommandRun
title: Read status bar rendering code in appChrome.tsx
description: Lines 720-800 of ui-tui/src/components/appChrome.tsx via terminal sed
resource: agentmemory://observation/obs_mu9idmc7_a0a5b93a89b8
tags: ["React Native TSX status bar", "terminal UI rendering", "color-coded severity indicators", "commandrun"]
timestamp: 2026-09-20T07:42:24.339059+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A terminal command read lines 720-800 of appChrome.tsx, revealing the status bar rendering logic in the Hermes TUI. The code conditionally renders context, focus, progress, duration, idle, compression, cache hit, latency, TPS, voice, session count, and background indicators, each with color-coded severity levels and a pipe separator.

## Facts
- File path: ~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx
- Lines 720-800 render conditional status bar components using React Native TSX
- Components include context label, focus indicator, progress bar, session duration, idle time, compression count, cache hit percentage, latency, TPS, voice label, session count, and background tasks
- Compression count colors: >=10 error, >=5 warn, else muted
- Cache hit colors: >=70 statusGood, >=40 statusWarn, else muted
- Voice label colors: starts with '●' error, '◉' warn, else muted
- All status items use '│' separator and truncate-end text wrapping

## Concepts
- React Native TSX status bar
- terminal UI rendering
- color-coded severity indicators

## Files
- `ui-tui/src/components/appChrome.tsx`

_Importance: 3 · Confidence: 1_
