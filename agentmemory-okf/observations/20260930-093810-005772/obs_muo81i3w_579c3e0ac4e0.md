---
type: FileRead
title: Read session-context-rail.tsx React components
description: Lines 373-414 of desktop shell session context rail
resource: agentmemory://observation/obs_muo81i3w_579c3e0ac4e0
tags: ["React components", "Codicon icons", "desktop shell session context", "session-context-rail.tsx", "fileread"]
timestamp: 2026-09-30T14:49:35.465475+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Read the tail end of session-context-rail.tsx, revealing the SessionContextChip and ConnectionRow React components used to display session context fields and desktop registry connections in the shell rail. The chip component handles pending states with a loading Codicon and uses accessible names for tooltips. This is routine UI code for the desktop application's session context display.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx
- File is 414 lines total, 16782 bytes, not truncated
- SessionContextChip component renders role/value pairs with Codicon debug-stackframe separator and optional loading spinner for Gateway role when pending
- ConnectionRow component renders ConnectionGlyph and truncatable connection label with tooltip
- File exports a cn utility function
- Placeholder values are dimmed via data-placeholder attribute to show unresolved fields visibly

## Concepts
- React components
- Codicon icons
- desktop shell session context
- session-context-rail.tsx

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx`

_Importance: 3 · Confidence: 1_
