---
type: Search
title: Search appChrome.tsx for Usage and status bar references
description: Investigating status bar rendering and Usage type usage
resource: agentmemory://observation/obs_mu9i1nf3_8aeb2801db1a
tags: ["status bar segments", "React TUI component", "field visibility filtering", "search"]
timestamp: 2026-09-20T07:33:05.867098+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Searched appChrome.tsx to locate status bar segment logic and Usage type integration. Found the StatusBarSegments interface, statusBarSegments factory, and field-visibility filtering mechanism keyed by statusBarFields.

## Facts
- File: ui-tui/src/components/appChrome.tsx
- Usage imported from @hermes/shared/gateway-events (line 3)
- StatusBarSegments interface exported at line 306
- statusBarSegments(cols) function at line 319
- statusBarFields prop defaults to null (line 495)
- Field filtering via statusBarFields.has(name) at line 520
- usage: Usage field present around line 962
- statusBarFields typed as null | ReadonlySet<string> (line 958)

## Concepts
- status bar segments
- React TUI component
- field visibility filtering

## Files
- `ui-tui/src/components/appChrome.tsx`

_Importance: 3 · Confidence: 1_
