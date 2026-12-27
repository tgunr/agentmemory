---
type: CommandRun
title: Verified ConnectionSwitcher wired into sidebar bundle
description: Ran terminal checks in /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mtd79r67_bcf871f44eb5
tags: ["ConnectionSwitcher", "sidebar bundle wiring", "React component integration", "commandrun"]
timestamp: 2026-08-28T17:02:50.572025+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

Confirmed ConnectionSwitcher is actually present in the built sidebar bundle (1 reference) and the far-left pop-up wrapper class exists. Source verification shows the component is imported at line 154 and rendered at line 1481 in src/app/chat/sidebar/index.tsx with iconOnly prop and an onConnect handler that navigates to the settings connections tab.

## Facts
- Built bundle: dist/assets/index-j0kBwE-M.js
- ConnectionSwitcher component refs in bundle: 1
- Far-left pop-up wrapper class "pb-1.5 pt-0.5" found in bundle
- Import at src/app/chat/sidebar/index.tsx line 154: import { ConnectionSwitcher } from './connection-switcher'
- JSX usage at line 1481: <ConnectionSwitcher iconOnly onConnect={() => navigate(`${SETTINGS_ROUTE}?tab=connections`)} />

## Concepts
- ConnectionSwitcher
- sidebar bundle wiring
- React component integration

## Files
- `dist/assets/index-j0kBwE-M.js`
- `src/app/chat/sidebar/index.tsx`

_Importance: 5 · Confidence: 1_
