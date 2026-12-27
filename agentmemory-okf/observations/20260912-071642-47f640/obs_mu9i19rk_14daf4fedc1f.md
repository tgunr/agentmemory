---
type: CommandRun
title: Searched TUI components for journey/status bar references
description: Ran grep in ~/.hermes/hermes-agent to locate status bar and Journey component definitions
resource: agentmemory://observation/obs_mu9i19rk_14daf4fedc1f
tags: ["grep search", "TUI components", "React/TypeScript component export", "commandrun"]
timestamp: 2026-09-20T07:32:48.173684+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

The command searched for a status bar implementation and the Journey component export in the Hermes TUI source. No status bar matches were found in appChrome.tsx, while journey.tsx defines the Journey component at line 136. This helps narrow down where the relevant TUI UI logic resides.

## Facts
- Search command changed directory to /Users/davec/.hermes/hermes-agent before grepping.
- Grep for JourneyStatusBar, bottom.*bar, and BottomBar in ui-tui/src/components/appChrome.tsx returned no matches.
- Grep for exports in ui-tui/src/components/journey.tsx returned: ui-tui/src/components/journey.tsx:136:export function Journey({ gw, onClose, t }: JourneyProps) {
- Command exited with code 0.

## Concepts
- grep search
- TUI components
- React/TypeScript component export

## Files
- `ui-tui/src/components/appChrome.tsx`
- `ui-tui/src/components/journey.tsx`

_Importance: 2 · Confidence: 1_
