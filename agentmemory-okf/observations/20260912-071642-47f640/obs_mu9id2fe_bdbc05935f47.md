---
type: FileRead
title: Read appChrome.tsx status bar segment logic
description: Lines 560-720 of ui-tui/src/components/appChrome.tsx in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mu9id2fe_bdbc05935f47
tags: ["TUI status bar rendering", "progressive disclosure", "micros→cents conversion", "HERMES_DEV_CREDITS", "fileread"]
timestamp: 2026-09-20T07:41:58.534107+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The agent inspected lines 560-720 of ui-tui/src/components/appChrome.tsx to review the TUI status bar rendering logic. The code lays out essential status/model/context segments first, then conditionally renders lower-priority tail metrics (bar, duration, compressions, voice, cache hit, latency, tps, background tasks, subagents) only if they fit in remaining width. A dev-only credits readout converts micros to cents and is hidden unless HERMES_DEV_CREDITS is enabled.

## Facts
- File read via sed: ui-tui/src/components/appChrome.tsx lines 560-720
- essentialWidth combines battery width, busy/notice slot width, separators, model text, and optional context label
- Tail segments render via whole-segment progressive disclosure in descending priority: bar, duration, compressions, voice, session count, bg, cost
- Dev-only credits segment converts micros to cents (divide by 10000) and self-hides unless HERMES_DEV_CREDITS is set
- Idle clock hides while busy and before first turn completes; shares duration breakpoint and width reservation
- Cache hit %, latency, and tokens-per-second segments self-hide when server omits their usage keys

## Concepts
- TUI status bar rendering
- progressive disclosure
- micros→cents conversion
- HERMES_DEV_CREDITS

## Files
- `~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 3 · Confidence: 1_
