---
type: CommandRun
title: Examined English i18n profiles and status sections
description: Python script read en.ts and printed lines 3171-3230+ around profiles/status/remoteOverride blocks
resource: agentmemory://observation/obs_mun4ocms_582a373a54a7
tags: ["i18n", "TypeScript translation strings", "Hermes desktop app", "profiles block", "remoteOverride", "commandrun"]
timestamp: 2026-09-29T20:27:36.816827+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

A Python script was run to inspect the English i18n translation file for the Hermes desktop app. It located the profiles block and printed surrounding lines, revealing the structure of profile-related translations, status indicator messages, and remote override connection strings. This matters for understanding the localization patterns and content around device switching and remote host connections.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- profiles block starts at byte index 152744
- Lines 3171-3187 show end of profiles block including allOnGateway, gateway, gatewayUnreachable, onGateway, switchTo, deleteOn, localDevice, switchDeviceTitle/Desc/Confirm, installDeviceTitle/Desc/Confirm, connectExistingInstead
- Line 3196 begins status: { block with unread, needsInput, working count-based translation functions
- Line 3202 begins remoteOverride: { block with menuItem, badge, title, description, urlLabel, urlPlaceholder, urlInvalid, tokenLabel, tokenPlaceholder, tokenSavedHint, plainTextOptIn, collisionWarning, confirmTitle, confirmNote, confirmBack, connect, connecting, disconnect, savedTitle, savedMessage, removedTitle, removedMessage, removeFailed, authFailedTitle, authFailedMessage, updateToken

## Concepts
- i18n
- TypeScript translation strings
- Hermes desktop app
- profiles block
- remoteOverride

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
