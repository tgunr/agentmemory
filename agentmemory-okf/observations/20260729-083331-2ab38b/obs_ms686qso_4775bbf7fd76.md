---
type: FileRead
title: Read profile-switcher.tsx lines 200-285
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
resource: agentmemory://observation/obs_ms686qso_4775bbf7fd76
tags: ["React component", "profile switching UI", "drag-and-drop reordering", "Zustand store", "hotkey handling", "fileread"]
timestamp: 2026-07-29T15:14:24.164932+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 3
confidence: 1
---
# Summary

Read the middle section of profile-switcher.tsx, which handles profile reorder haptics, mount-time active profile refresh, the global create-profile hotkey, and renders the profile-switching rail UI with pill toggles, condensed dropdown, and drag-drop sortable profile list.

## Facts
- Line 200 calls setProfileOrder(arrayMove(ids, from, to)) followed by reorderCommitHaptic() inside a drag-end handler
- Lines 207-209 use useEffect with empty deps to call refreshActiveProfile() on mount so profiles created elsewhere appear
- Lines 213-224 watch $profileCreateRequest via useStore, compare against a useRef, and call setCreateOpen(true) when the profile.create hotkey fires
- The return JSX renders a profile rail (role="tablist") with ProfilePill toggles for default/all views, a ProfileDropdown for condensed mode, an AddProfileButton, and a DndContext/SortableContext drag-and-drop list
- Drag reorder uses horizontalListSortingStrategy, closestCenter collision detection, and stepThroughCells modifier

## Concepts
- React component
- profile switching UI
- drag-and-drop reordering
- Zustand store
- hotkey handling

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 3 · Confidence: 1_
