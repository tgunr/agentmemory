---
type: FileRead
title: Read appChrome.tsx lines 640-669
description: Conditional HUD text rendering in ui-tui component
resource: agentmemory://observation/obs_mruk2wmv_2515d7bfb9b6
tags: ["React Native", "TypeScript", "conditional rendering", "HUD (heads-up display)", "appChrome", "fileread"]
timestamp: 2026-07-21T11:14:06.387094+00:00
source: agentmemory
session_id: 20260721_060848_6cb7c8
importance: 3
confidence: 1
---
# Summary

Read a section of the appChrome.tsx TUI component showing conditionally rendered Text segments (subagent chain count, resume hint, dev credits) followed by SpawnHud, which renders last due to its dynamic width. The file is 809 lines total and the read was truncated at line 669, requiring offset 670 to continue.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx
- Read lines 640-669 of 809 total lines; file size 29456 bytes
- Read was truncated; continuation offset is 670
- Content renders conditional Text segments for subagent count (⛓), resume hint, dev credits, then SpawnHud last
- SpawnHud renders last because its width is dynamic; overflow truncates the HUD itself rather than budgeted segments

## Concepts
- React Native
- TypeScript
- conditional rendering
- HUD (heads-up display)
- appChrome

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 3 · Confidence: 1_
