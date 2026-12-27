---
type: CommandRun
title: StatusRule and battery status found in appLayout.tsx
description: grep search in ~/.hermes/hermes-agent/ui-tui/src/components/appLayout.tsx
resource: agentmemory://observation/obs_mu9icrfl_d1b7a1e683b7
tags: ["UI component props", "battery status display", "React component import", "commandrun"]
timestamp: 2026-09-20T07:41:44.284678+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Searched appLayout.tsx for StatusRule and battery/tps references. Found StatusRule imported from appChrome.js and rendered with a battery prop derived from ui.batteryStatus. No tps references were found.

## Facts
- StatusRule imported on line 29 from ./appChrome.js along with GoodVibesHeart, StickyPromptTracker, TranscriptScrollbar
- StatusRule component used on line 497
- StatusRule receives battery prop on line 498: battery={ui.battery ? ui.batteryStatus : null}

## Concepts
- UI component props
- battery status display
- React component import

## Files
- `ui-tui/src/components/appLayout.tsx`
- `ui-tui/src/components/appChrome.js`

_Importance: 3 · Confidence: 1_
