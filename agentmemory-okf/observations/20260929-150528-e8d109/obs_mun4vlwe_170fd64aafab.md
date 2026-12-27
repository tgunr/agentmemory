---
type: FileRead
title: Read i18n type definitions for fleet, status, and remote override
description: Lines 2648-2697 of 4652 in desktop i18n/types.ts
resource: agentmemory://observation/obs_mun4vlwe_170fd64aafab
tags: ["TypeScript type definitions", "i18n localization", "desktop app UI strings", "translation function signatures", "remote override settings", "fileread"]
timestamp: 2026-09-29T20:33:15.419715+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

A truncated read of the desktop app's i18n type file exposed translation-key and function-signature types for fleet connections, status counts, and remote override settings. This matters for keeping TypeScript i18n schemas aligned with the UI's localization and configuration flows.

## Facts
- Read /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts with offset 2648 and limit 50; output contained lines 2648-2697 and was truncated, with total_lines 4652 and file_size 134170.
- The next read should use offset 2698 to continue.
- Definitions include connection/profile strings: switchToConnection(name: string), switchConnectionFailed(name: string), manageProfiles, and connectGateway.
- A fleet object defines allOnGateway; gateway(gateway), gatewayUnreachable(gateway), onGateway(name, gateway), switchTo(name, gateway), deleteOn(gateway), localDevice, switchDeviceTitle, switchDeviceDesc, switchDeviceConfirm, installDeviceTitle, installDeviceDesc, installDeviceConfirm, and connectExistingInstead.
- A status object defines unread(count: number), needsInput(count: number), and working(count: number).
- A remoteOverride object defines menuItem, badge(host), title(profile), description, urlLabel, urlPlaceholder, urlInvalid, tokenLabel, tokenPlaceholder, tokenSavedHint, plainTextOptIn, collisionWarning(label), confirmTitle, confirmNote(profile, host), confirmBack, connect, connecting, disconnect, savedTitle, savedMessage(profile, host), removedTitle, removedMessage(profile), and removeFailed.

## Concepts
- TypeScript type definitions
- i18n localization
- desktop app UI strings
- translation function signatures
- remote override settings

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`

_Importance: 2 · Confidence: 1_
