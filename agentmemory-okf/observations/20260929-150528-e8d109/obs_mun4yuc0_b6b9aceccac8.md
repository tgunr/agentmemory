---
type: FileRead
title: Read i18n strings for status, project switcher, remote override, profile actions
description: sed -n '3188,3310p' of desktop en.ts translation file
resource: agentmemory://observation/obs_mun4yuc0_b6b9aceccac8
tags: ["i18n localization", "TypeScript translation object", "remote host override", "profile management", "SOUL.md persona config", "pluralization string helpers", "fileread"]
timestamp: 2026-09-29T20:35:46.317695+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

A routine i18n file read surfaced English UI strings for session status, project switching, remote host connections, and profile management. These are user-facing localization values relevant to the desktop app's settings and profile flows. The truncated output means any later translation keys beyond line 3310 remain unknown.

## Facts
- Read lines 3188-3310 of /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts using sed.
- Translation exports include status.unread/needsInput/working count-based singular/plural strings (e.g. "1 unread session" vs "${count} unread sessions").
- projectSwitcher contains title "Project", allProjects "All projects", newProject "New project…".
- remoteOverride covers connect/disconnect flows: menuItem, badge "Runs on ${host}", confirmTitle, confirmNote warning that remote computer runs commands and reads files, authFailedTitle/authFailedMessage for rejected saved tokens, plainTextOptIn about saving token unencrypted without secure key storage, collisionWarning about existing gateway name.
- Profile actions strings include setAsDefault, defaultSet, failedSetDefault, defaultDescription ("Used when Hermes opens and for new chats. Existing sessions stay in their profiles."), rename, exportMenu, editSoul ("Edit SOUL.md…"), copySetup, modelLabel, skillsLabel, notSet, soulDesc, soulMissing, soulPlaceholder with mode placeholder (cloned/empty).
- Output was truncated after soulPlaceholder section; remaining strings beyond line 3310 were not included.

## Concepts
- i18n localization
- TypeScript translation object
- remote host override
- profile management
- SOUL.md persona config
- pluralization string helpers

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 2 · Confidence: 1_
