---
type: FileRead
title: Read StatusRule component rendering logic in appChrome.tsx
description: Lines 555-720 of ui-tui/src/components/appChrome.tsx in hermes-agent project
resource: agentmemory://observation/obs_munyhur6_2a03bc028a06
tags: ["Terminal UI status bar rendering", "Progressive disclosure layout", "React component StatusRule", "Width-based segment prioritization", "fileread"]
timestamp: 2026-09-30T10:22:22.191486+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

Read the StatusRule component source to understand how the terminal TUI status bar calculates layout widths, applies progressive disclosure for tail segments, and prioritizes essential info (model, context, status) over optional metadata when terminal space is constrained.

## Facts
- File: ui-tui/src/components/appChrome.tsx, lines 555-720
- Component: StatusRule receiving StatusRuleProps (turnStartedAt, voiceLabel, onSessionCountClick, t)
- Uses messages() translation hook and renders battery, context usage %, model label, status text
- Implements progressive disclosure: tail segments (bar, duration, compressions, voice, session count, bg, cost) drop in priority order when terminal width is insufficient
- Essential left segments (indicator/model/context) are pinned and never shrink; cwd/branch on right yields first
- Credits notice replaces status slot only when idle; FaceTicker wins when busy (R1 render priority)
- Notice slot shrinks/truncates (R3-M7) with NOTICE_RESERVE_MAX = 24 to avoid crushing model/context
- Status bar field visibility gated by display.status_bar.fields (null = show all, Set = custom subset)

## Concepts
- Terminal UI status bar rendering
- Progressive disclosure layout
- React component StatusRule
- Width-based segment prioritization

## Files
- `ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
