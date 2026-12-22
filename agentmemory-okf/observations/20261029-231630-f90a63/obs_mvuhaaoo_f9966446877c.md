---
type: CommandRun
title: Grep commit 27c02f6326 of profile-switcher.tsx for filter/slice/compact/overflow patterns
description: Ran in ~/.hermes/hermes-agent; searched a specific git blob of apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
resource: agentmemory://observation/obs_mvuhaaoo_f9966446877c
tags: ["React component filtering", "UI overflow handling", "Git blob inspection", "Compact rail dropdown pattern", "commandrun"]
timestamp: 2026-10-30T04:34:41.684466+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 3
confidence: 1
---
# Summary

Inspected a historical version of the profile-switcher React component to locate filtering, slicing, and compact/overflow UI patterns. The grep revealed usage of use-session-slice store, filtering of non-default profiles, compact condensed rail/dropdown UI with overflow handling, and filter(Boolean) array cleanup patterns. This informs how profile lists are rendered and clipped in the sidebar.

## Facts
- Command: git show 27c02f6326:apps/desktop/src/app/chat/sidebar/profile-switcher.tsx | grep -n "filter\|slice\|LIMIT\|max-h\|overflow\|compact" | head -30
- Exit code 0, no error; 12 matching lines found
- Line 61: import { useStoreSelector } from '@/lib/use-session-slice'
- Line 387: profiles.filter(profile => !profile.is_default) filters out default profiles
- Lines 571, 593, 867, 907, 913 relate to compact rail/dropdown UI with overflow-x-auto and overflow-hidden handling
- Lines 1491, 1494, 1503, 1569 use .filter(Boolean) and mention overflow-x strip clipping overshoot
- File path searched: apps/desktop/src/app/chat/sidebar/profile-switcher.tsx at commit 27c02f6326

## Concepts
- React component filtering
- UI overflow handling
- Git blob inspection
- Compact rail dropdown pattern

## Files
- `apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 3 · Confidence: 1_
