---
type: Search
title: Found prior session adding projects to status bar
description: Session 20260929_150528_e8d109, titled “Add projects to bottom bar”
resource: agentmemory://observation/obs_muo0b4me_3156dc22dc45
tags: ["status bar items", "project switcher", "profile-scoped navigation", "session anchoring", "i18n strings", "TypeScript", "search"]
timestamp: 2026-09-30T11:13:07.618230+00:00
source: agentmemory
session_id: 20260930_061238_e12ce3
importance: 7
confidence: 1
---
# Summary

A session search surfaced a prior desktop feature session about adding projects to the bottom/status bar. The work introduced a profile-scoped project switcher, wired it as a locked-visible status-bar item, and added i18n copy and types.

## Facts
- session_search query “projects status bar” returned desktop session 20260929_150528_e8d109 from September 29, 2026 at 03:05 PM, model default.
- The prior assistant added a ProjectSwitcher component in apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx, modeled on the existing profile switcher; it shows the current project glyph and chevron, lists the profile’s projects, and selection calls goToProject(id, { newSession: true }) to open a fresh session at that project root while leaving existing chats open.
- “All projects” exits project scope; in All-profiles mode the switcher is hidden because there is no single project namespace to select.
- apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx registers a project-switcher status-bar item with lockedVisible: true and toggleLabel: copy.toggleProject so it appears in the right-click “Show in status bar” menu.
- apps/desktop/src/i18n/types.ts adds toggleProject: string; apps/desktop/src/i18n/en.ts adds a projectSwitcher block and toggleProject: 'Project'.
- Status bar shows the current project label or “All projects”; clicking opens the profile-scoped project list, and choosing a project opens a new session anchored at that project’s root without closing existing chats.

## Concepts
- status bar items
- project switcher
- profile-scoped navigation
- session anchoring
- i18n strings
- TypeScript

## Files
- `apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/types.ts`
- `apps/desktop/src/i18n/en.ts`

_Importance: 7 · Confidence: 1_
