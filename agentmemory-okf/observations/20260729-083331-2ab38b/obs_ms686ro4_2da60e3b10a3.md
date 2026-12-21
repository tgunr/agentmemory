---
type: FileRead
title: Read ProfileSquare and ProfilePill components in profile-switcher.tsx
description: Offset 490, limit 160 lines in chat sidebar profile switcher file
resource: agentmemory://observation/obs_ms686ro4_2da60e3b10a3
tags: ["React component", "drag and drop (useSortable)", "long press gesture", "context menu", "profile switcher", "fileread"]
timestamp: 2026-07-29T15:14:25.294758+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 2
confidence: 1
---
# Summary

Read lines 490-603 of profile-switcher.tsx, revealing the ProfilePill and ProfileSquare React components that power the chat sidebar profile switcher. ProfileSquare supports drag sorting, long-press color picking, hover-based backend prewarming, and context-menu rename/delete actions. This is routine file inspection with no modifications made.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
- ProfilePill component renders a ghost icon button with Codicon glyph, tooltip, and active state styling
- ProfileSquareProps interface includes callbacks: onSelect, onDelete, onEditSoul, onRecolor, onRename
- LONG_PRESS_MS constant is 450 for the "hard press" color picker gesture
- ProfileSquare uses useSortable for drag reordering, useProfilePrewarm for backend prewarming on hover, and Popover/ContextMenu for color picker and context actions
- Active profile square renders a color ring via inset border and full opacity fill

## Concepts
- React component
- drag and drop (useSortable)
- long press gesture
- context menu
- profile switcher

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 2 · Confidence: 1_
