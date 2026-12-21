---
type: FileRead
title: Read ui-tui active session switcher focus markers
description: Compiled and source markers for current session selection and row styling
resource: agentmemory://observation/obs_mtydzft4_71425939eedc
tags: ["active session switcher", "currentSessionId", "selectedSessionRowStyle", "closeFallbackAfterClose", "React TypeScript UI components", "compiled dist bundle", "fileread"]
timestamp: 2026-09-12T12:53:56.292019+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

A focused read of /tmp/ku_focus.txt surfaced markers connecting compiled ui-tui bundle code with the active session switcher source. The key logic centers on currentSessionId, selected row styling, and fallback selection when the current session closes. This helps locate where session switching and current-session state are implemented across dist and src.

## Facts
- The read file /tmp/ku_focus.txt contains 26 lines of selected markers for ui-tui session selection logic.
- In ./ui-tui/dist/entry.js, currentSessionId appears around lines 81884-82330; the wire field current_session_id is set at line 81930 and sessionId is set at line 82164.
- currentSessionSelectionIndex returns the index of a session where Boolean(s.current) is true or s.id equals currentSessionId; selection advance uses Math.min(index + 1, maxSel) at line 81962.
- closeFallbackAfterClose is called with target.id, currentSessionId, and remaining at line 82025; it returns early when currentSessionId is missing or closedId differs from currentSessionId at lines 82440-82441.
- selectedSessionRowStyle is defined at dist line 82431 and newSessionMarkerColor at line 82435; the dist export list at line 82330 includes these helpers plus resume and hint utilities.
- In ./ui-tui/src/components/activeSessionSwitcher.tsx, selectedSessionRowStyle is exported at line 160; currentSessionId is typed as null | string at lines 179 and 199, and the index and fallback logic mirrors the dist implementation at lines 181-202.

## Concepts
- active session switcher
- currentSessionId
- selectedSessionRowStyle
- closeFallbackAfterClose
- React TypeScript UI components
- compiled dist bundle

## Files
- `/tmp/ku_focus.txt`
- `./ui-tui/dist/entry.js`
- `./ui-tui/src/components/activeSessionSwitcher.tsx`

_Importance: 2 · Confidence: 1_
