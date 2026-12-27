---
type: Search
title: No matches for "project" in sidebar switchers or "project-scope" in git history
description: Investigation of desktop app sidebar/statusbar project-scope references
resource: agentmemory://observation/obs_mv2pm5t3_60366ca089bd
tags: ["project-scope", "sidebar switcher", "statusbar hook", "search"]
timestamp: 2026-10-10T18:10:19.236987+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

A search was conducted to find project-scope related code in the desktop sidebar switchers and statusbar hook. Neither file contains "project" references, and git history has no commits touching "project-scope" in the statusbar file. This suggests project-scope is not yet implemented in these UI components.

## Facts
- Searched app/chat/sidebar/profile-dropdown-switcher.tsx and connection-switcher.tsx for "project" (case-insensitive) — no matches
- Ran git log -S "project-scope" on apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx — no commits found
- Both searches returned empty results

## Concepts
- project-scope
- sidebar switcher
- statusbar hook

## Files
- `apps/desktop/src/app/chat/sidebar/profile-dropdown-switcher.tsx`
- `apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
