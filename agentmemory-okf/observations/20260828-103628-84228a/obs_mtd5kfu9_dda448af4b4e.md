---
type: file_edit
title: Add icon-only mode to ConnectionSwitcherTrigger component
description: Sidebar connection switcher in desktop app
resource: agentmemory://observation/obs_mtd5kfu9_dda448af4b4e
tags: ["React component props", "icon-only button mode", "sidebar UI", "TypeScript interface", "file_edit"]
timestamp: 2026-08-28T16:15:09.870925+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

A patch added an icon-only mode to the ConnectionSwitcherTrigger component in the desktop app's sidebar. When iconOnly is true, the component renders a compact square button showing a connection glyph or globe icon instead of a text label, intended for the far-left sidebar gateway switch so switching connections never forces the sidebar to widen.

## Facts
- Added `iconOnly: boolean` prop to `ConnectionMenuProps` interface
- Added `iconOnly` parameter to `ConnectionSwitcherTrigger` function destructuring
- New icon-only branch renders a square `h-7 w-7` ghost button with `ConnectionGlyph` or globe `Codicon` instead of inline label
- Used for far-left sidebar gateway switch so switching connections never forces the sidebar wider
- Patch applied successfully; lint skipped (no linter for .tsx files)

## Concepts
- React component props
- icon-only button mode
- sidebar UI
- TypeScript interface

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 5 · Confidence: 1_
