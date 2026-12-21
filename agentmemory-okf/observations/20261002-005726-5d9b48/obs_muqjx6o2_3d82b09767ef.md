---
type: FileRead
title: Read profile-switcher.tsx desktop chat sidebar
description: Read of desktop chat sidebar profile switcher component returned truncated import and definition output
resource: agentmemory://observation/obs_muqjx6o2_3d82b09767ef
tags: ["React component", "dnd-kit drag reorder", "Nanostores stores", "profile switcher", "desktop chat sidebar", "fileread"]
timestamp: 2026-10-02T05:57:41.755213+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 2
confidence: 1
---
# Summary

The tool read the desktop chat sidebar profile switcher component. The output exposed its dependency structure around profile selection, connection and fleet state, drag reorder behavior, and UI dialogs, but the body was truncated before implementation could be analyzed.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
- The component imports drag-and-drop APIs from @dnd-kit/core and @dnd-kit/sortable, including DndContext, useSortable, SortableContext, arrayMove, PointerSensor, KeyboardSensor, and sortableKeyboardCoordinates.
- It also imports React hooks, react-router useNavigate, Nanostores via @nanostores/react, app profile, connection, fleet, and notification stores, plus profile-related UI components and dialogs.
- The returned file content was truncated after the initial import block around line 100, so implementation details beyond imports were not available.

## Concepts
- React component
- dnd-kit drag reorder
- Nanostores stores
- profile switcher
- desktop chat sidebar

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 2 · Confidence: 1_
