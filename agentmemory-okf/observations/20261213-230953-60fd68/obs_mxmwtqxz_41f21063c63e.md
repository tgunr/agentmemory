---
type: CommandRun
title: Search for storage patterns in desktop app
description: Investigating plugin storage and localStorage usage
resource: agentmemory://observation/obs_mxmwtqxz_41f21063c63e
tags: ["plugin storage", "localStorage", "data persistence", "hermes-bots", "commandrun"]
timestamp: 2026-12-14T06:46:58.727988+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The agent executed a series of grep commands to locate where storage mechanisms (plugin storage and localStorage) are implemented or referenced. This is part of an investigation into how data is persisted within the desktop application and its plugins.

## Facts
- apps/desktop/src/plugins/hermes-bots/shared.ts:15 contains a comment about "Captured in register() so components can reach plugin storage."
- grep search for "storage" in plugin-sdk and shared.ts files returned a match in hermes-bots.
- grep for "localStorage.setItem" or "pluginStorage" identified several test files in the desktop app.

## Concepts
- plugin storage
- localStorage
- data persistence
- hermes-bots

## Files
- `apps/desktop/src/plugins/hermes-bots/shared.ts`
- `apps/desktop/src/app/settings/notifications-settings.test.tsx`
- `apps/desktop/src/app/chat/browser-popout-handoff.test.tsx`
- `apps/desktop/src/app/chat/composer/hooks/use-composer-submit.send-then-close.test.tsx`
- `apps/desktop/src/app/chat/composer/hooks/use-composer-draft.persist-window.test.tsx`
- `apps/desktop/src/app/retirement-view.test.tsx`

_Importance: 4 · Confidence: 1_
