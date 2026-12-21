---
type: FileRead
title: Read English i18n strings for gateway, status, and remote override UI
description: Lines 3215-3275 of apps/desktop/src/i18n/en.ts in Hermes desktop app
resource: agentmemory://observation/obs_munyvk13_893efe2477d7
tags: ["i18n translation strings", "UI localization", "Hermes desktop app", "gateway profiles", "remote override", "fileread"]
timestamp: 2026-09-30T10:33:01.476491+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 3
confidence: 1
---
# Summary

Read lines 3215-3275 of the English i18n file for the Hermes desktop app, revealing UI translation strings for gateway profile management, session status indicators, project switcher, and remote host override functionality. These strings support connecting profiles to remote Hermes instances, switching between local and remote devices, and displaying session counts.

## Facts
- File read: apps/desktop/src/i18n/en.ts via sed command
- Gateway strings include allOnGateway, gatewayUnreachable, onGateway, switchTo, deleteOn
- Local device strings include installDeviceTitle, installDeviceDesc, connectExistingInstead
- Status strings cover unread, needsInput, and working session counts with pluralization
- Project switcher strings include title, allProjects, newProject
- Remote override strings cover menuItem, badge, title, urlLabel/Placeholder/Invalid, tokenLabel/Placeholder/SavedHint, plainTextOptIn, collisionWarning, confirmTitle/Note/Back/Connect/Connecting/Disconnect, savedTitle/Message, removedTitle/Message, removeFailed, authFailedTitle/Message

## Concepts
- i18n translation strings
- UI localization
- Hermes desktop app
- gateway profiles
- remote override

## Files
- `apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
