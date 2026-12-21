---
type: CommandRun
title: Extracted overlay utility function implementations
description: Searched overlayPrimitives.tsx and overlayControls.tsx for chipRowProps, clampOverlayWidth, windowItems exports
resource: agentmemory://observation/obs_mvwjofkq_31b4b0287a87
tags: ["overlay primitive components", "TUI layout utilities", "windowed list pagination", "commandrun"]
timestamp: 2026-10-31T15:17:12.790848+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 4
confidence: 1
---
# Summary

Ran grep commands to locate and extract implementations of three exported UI utility functions across overlay component files. All three targets were found with full source: chipRowProps and clampOverlayWidth in overlayPrimitives.tsx, windowItems in overlayControls.tsx. This establishes the shared overlay styling and pagination primitives used by the TUI.

## Facts
- chipRowProps at overlayPrimitives.tsx:105 returns { backgroundColor?, bold, color? } based on listRowStyle
- clampOverlayWidth at overlayPrimitives.tsx:15 clamps preferred width between min and cap, defaulting min to 24
- windowItems at overlayControls.tsx:32 returns { items, offset } using windowOffset for pagination
- Working directory: /Users/davec/.hermes/hermes-agent/ui-tui

## Concepts
- overlay primitive components
- TUI layout utilities
- windowed list pagination

## Files
- `src/components/overlayPrimitives.tsx`
- `src/components/overlayControls.tsx`

_Importance: 4 · Confidence: 1_
