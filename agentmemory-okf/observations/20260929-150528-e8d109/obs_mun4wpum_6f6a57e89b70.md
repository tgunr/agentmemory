---
type: CommandRun
title: Read English i18n strings from en.ts lines 3191-3315
description: Terminal sed command extracted localization strings for profiles, remote override, and SOUL.md editing
resource: agentmemory://observation/obs_mun4wpum_6f6a57e89b70
tags: ["i18n", "localization strings", "Hermes desktop app", "commandrun"]
timestamp: 2026-09-29T20:34:07.195199+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

A terminal command extracted lines 3191-3315 from the English i18n file, revealing localization strings for profile management, remote host connections, and SOUL.md persona editing in the Hermes desktop app. This provides insight into the UI strings used for profile configuration and remote execution features.

## Facts
- Command: sed -n '3191,3315p' /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Strings include projectSwitcher, status (unread/needsInput/working), remoteOverride (menuItem, badge, title, description, urlLabel, tokenLabel, confirmTitle, connect, disconnect, savedTitle, authFailedTitle, updateToken), actions, color, openInNewWindow, setAsDefault, defaultProfile, skills, env, rename, exportMenu, editSoul, copySetup, modelLabel, skillsLabel, notSet, soulDesc, soulMissing, soulOptional, soulPlaceholder
- remoteOverride section covers connecting profiles to remote Hermes hosts with token management, collision warnings, and confirmation dialogs
- soulPlaceholder uses a mode parameter for default system prompt/persona text

## Concepts
- i18n
- localization strings
- Hermes desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
