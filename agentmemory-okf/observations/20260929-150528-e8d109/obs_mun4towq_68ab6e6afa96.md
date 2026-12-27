---
type: FileRead
title: Read i18n types.ts profiles section
description: Inspected profile and fleet management string definitions
resource: agentmemory://observation/obs_mun4towq_68ab6e6afa96
tags: ["i18n", "profiles", "fleet management", "gateway switching", "TypeScript types", "fileread"]
timestamp: 2026-09-29T20:31:46.009601+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

Inspected the i18n type definitions for the profiles feature, covering profile list actions, import/export, connection switching, and fleet/gateway management including device switching and installation prompts.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts, line 2628 starts `profiles: {`
- Profile strings include close, nameHint, title, count, search, loading, newProfile, importProfile, exportProfile, exportMenu, imported, exported, failedImport, failedExport, allProfiles, showAllProfiles, switchToProfile, switchToConnection, switchConnectionFailed, manageProfiles, connectGateway
- Nested `fleet` object includes allOnGateway, gateway, gatewayUnreachable, onGateway, switchTo, deleteOn, localDevice, switchDeviceTitle, switchDeviceDesc, switchDeviceConfirm, installDeviceTitle, installDeviceDesc
- `importProfile`/`exportProfile` are verb+noun stand-alone titles; per-profile menus use bare `exportMenu`

## Concepts
- i18n
- profiles
- fleet management
- gateway switching
- TypeScript types

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`

_Importance: 3 · Confidence: 1_
