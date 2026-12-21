---
type: FileRead
title: Read i18n type definitions lines 2700-2725
description: apps/desktop/src/i18n/types.ts in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_munyxt0y_b55fcbb324f1
tags: ["i18n types", "TypeScript interface", "translation keys", "desktop app localization", "fileread"]
timestamp: 2026-09-30T10:34:46.447857+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 3
confidence: 1
---
# Summary

Read a slice of TypeScript i18n type definitions from the desktop app, revealing translation key shapes for device switching, installation, status indicators, and remote override UI strings. This is a routine inspection of localization type contracts.

## Facts
- Command read lines 2700-2725 of apps/desktop/src/i18n/types.ts via sed
- Exit code 0, successful read with no errors
- Defines switchTo(name, gateway) and deleteOn(gateway) as functions returning string
- Contains string keys: localDevice, switchDeviceTitle/Desc/Confirm, installDeviceTitle/Desc/Confirm, connectExistingInstead
- Contains status sub-interface with unread/needsInput/working functions taking count
- Contains remoteOverride sub-interface with menuItem, badge, title, description, urlLabel/Placeholder/Invalid, tokenLabel

## Concepts
- i18n types
- TypeScript interface
- translation keys
- desktop app localization

## Files
- `apps/desktop/src/i18n/types.ts`

_Importance: 3 · Confidence: 1_
