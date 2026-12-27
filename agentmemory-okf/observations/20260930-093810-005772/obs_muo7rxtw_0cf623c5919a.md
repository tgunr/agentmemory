---
type: Search
title: Found gateway/profile/project switcher references in desktop app
description: search_files across /Users/davec/.hermes/hermes-agent/apps/desktop/src
resource: agentmemory://observation/obs_muo7rxtw_0cf623c5919a
tags: ["profile-switcher", "gateway-switcher", "project-switcher", "desktop app sidebar", "statusbar items", "search"]
timestamp: 2026-09-30T14:42:09.280830+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

A file search across the desktop app source found 12 matches for gateway/profile/project switcher patterns. The switcher components live primarily in app/chat/sidebar/ and are referenced by statusbar hooks, test files, and plugin code. This establishes where profile and project switching UI is implemented and integrated.

## Facts
- 12 total matches found for pattern gateway-switcher|profile-switcher|project-switcher
- profile-switcher.tsx is referenced in canonical-chat.ts at line 172 via SETTINGS_ROUTE
- profile-dropdown-switcher.tsx has data-slot="profile-switcher" at line 170 and slot="profile-switcher-gateway" at line 231
- project-dropdown-switcher.tsx has data-slot="project-switcher" at line 84
- Multiple test files import ProfileRail from './profile-switcher': profile-rail-status, profile-rail-fleet, profile-rail-connect
- use-statusbar-items.tsx defines statusbar items with ids gateway-switcher (489), profile-switcher (497), project-switcher (507)
- statusbar-controls.tsx references profile-switcher.tsx Popover/ContextMenu/Tooltip trigger stacking at line 249

## Concepts
- profile-switcher
- gateway-switcher
- project-switcher
- desktop app sidebar
- statusbar items

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/canonical-chat.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-dropdown-switcher.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-dropdown-switcher.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-rail-status.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-rail-fleet.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-rail-connect.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-controls.tsx`

_Importance: 4 · Confidence: 1_
