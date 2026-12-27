---
type: Search
title: Search desktop TS files for launch mode and connection settings
description: Searched /Users/davec/.hermes/hermes-agent/apps/desktop for launchMode, connections, primary strings, and lastUsed across up to 30 TypeScript files
resource: agentmemory://observation/obs_mtd48sah_df9ddc8f9475
tags: ["TypeScript desktop app", "gateway connection registry", "launch mode last-used primary", "i18n translation types", "e2e fixture", "search"]
timestamp: 2026-08-28T15:38:06.519147+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

A search across desktop TypeScript files surfaced several places where gateway launch behavior and connection settings are modeled. The hits include type definitions, i18n strings for a last-used gateway feature, store state, tests, and an e2e fixture, suggesting this is an active feature area for connection launch and primary gateway handling.

## Facts
- Search used file_glob *.ts with limit 30 in /Users/davec/.hermes/hermes-agent/apps/desktop and returned total_count 30 grouped matches.
- src/global.d.ts contains connections around line 160, primary at line 882, launchMode optional union at line 885 with values 'last-used' and 'primary', lastUsed optional string at line 888, and connections at line 892.
- src/i18n/en.ts lines 760-766 defines launchModeTitle and launchModeDesc about returning to the last-used gateway session at startup and opening on the Primary gateway when off.
- src/i18n/zh.ts lines 961-967 provides the Chinese equivalents for the same launch mode labels and descriptions.
- src/i18n/types.ts lines 641-651 and 1874 declares connection-related translation fields including launchModeTitle, launchModeDesc, primaryPill, and primaryBadge.
- src/store/gateway.ts lines 135-136 include primaryConnectionId as null or string and primaryProfile.
- src/store/session-request-router.test.ts line 190 sets a connections registry with a local connection for testing.
- e2e/fleet-profile-rail.spec.ts lines 171-173 include launchMode primary, lastUsed local, and a connections array in an e2e fixture.
- Other matches include src/sdk/index.ts line 758 for a connections async method, src/sdk/index.test.ts connection fixtures, src/themes/types.ts primary and primaryForeground, src/store/projects.ts primaryPath, and src/lib/connection-display.ts connections.

## Concepts
- TypeScript desktop app
- gateway connection registry
- launch mode last-used primary
- i18n translation types
- e2e fixture

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/global.d.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/zh.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/gateway.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-request-router.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/e2e/fleet-profile-rail.spec.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/sdk/index.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/sdk/index.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/themes/types.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts`

_Importance: 3 · Confidence: 1_
