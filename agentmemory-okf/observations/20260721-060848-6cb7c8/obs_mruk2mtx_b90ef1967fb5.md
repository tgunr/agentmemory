---
type: FileRead
title: Read appChrome.tsx component logic
description: Examining UI rendering logic for subagent hints and cost displays
resource: agentmemory://observation/obs_mruk2mtx_b90ef1967fb5
tags: ["React components", "Terminal UI responsiveness", "Width-budgeted rendering", "Subagent status indicators", "fileread"]
timestamp: 2026-07-21T11:13:53.681717+00:00
source: agentmemory
session_id: 20260721_060848_6cb7c8
importance: 3
confidence: 1
---
# Summary

The user is inspecting the implementation of the appChrome component in the UI-TUI. This specific section covers how the interface manages space for metadata like subagent status, cost, and developer credits in a terminal environment.

## Facts
- The component handles displaying "resume hints" when subagents are working in the background.
- The UI includes logic for displaying usage cost (USD) and dev credits.
- UI elements like subagent counts and cost text are width-budgeted to drop off on narrow terminals.
- A session count click handler is implemented with stopImmediatePropagation.

## Concepts
- React components
- Terminal UI responsiveness
- Width-budgeted rendering
- Subagent status indicators

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 3 · Confidence: 1_
