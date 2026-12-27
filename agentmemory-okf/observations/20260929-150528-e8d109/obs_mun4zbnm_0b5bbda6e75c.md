---
type: FileRead
title: Read profile-switcher.tsx lines 120-139 (profile status indicators)
description: Partial read of sidebar profile switcher component covering status dot colors and accessible labels
resource: agentmemory://observation/obs_mun4zbnm_0b5bbda6e75c
tags: ["React TypeScript component", "Tailwind CSS status color classes", "accessibility a11y labels", "profile status indicators", "color semantics for needs-input, working, unread", "drag-reorder and long-press interactions", "fileread"]
timestamp: 2026-09-29T20:36:08.765656+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

The read covered the middle of the profile switcher component, where profile status indicators are defined. It shows how profile states map to Tailwind color classes consistent with session dots and how accessibility text encodes counts and urgency. This matters for keeping sidebar profile indicators visually and semantically aligned with session status.

## Facts
- File read was partial: offset 120, limit 20, showing lines 120-139 of 1625 total lines (62,589 bytes); next read should use offset 140.
- Defines PROFILE_DROPDOWN_THRESHOLD = 13, likely a dropdown interaction threshold.
- Comment references issue #91710: a profile that finished, blocked, or is still working while another was selected gets an indicator on its rail square and dropdown row.
- PROFILE_STATUS_DOT_CLASS maps ProfileDotState 'needs-input' to 'bg-amber-500', 'working' to 'bg-(--ui-accent)', and 'unread' to 'bg-(--ui-success)', mirroring the session status dot palette.
- profileStatusLabel(p, summary) builds a11y/tooltip text listing all non-zero counts, most urgent first, and includes counts in the accessible name so state is not conveyed by color alone.
- Line 120 notes drag-reorder and long-press-recolor live only on the squares path, not the dropdown.

## Concepts
- React TypeScript component
- Tailwind CSS status color classes
- accessibility a11y labels
- profile status indicators
- color semantics for needs-input, working, unread
- drag-reorder and long-press interactions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 2 · Confidence: 1_
