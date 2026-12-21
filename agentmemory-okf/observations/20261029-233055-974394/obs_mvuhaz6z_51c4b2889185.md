---
type: file_edit
title: Add project and profile i18n strings
description: Patch to en_projects.ts for profile move messaging
resource: agentmemory://observation/obs_mvuhaz6z_51c4b2889185
tags: ["i18n localization", "TypeScript translation strings", "desktop app UI", "file_edit"]
timestamp: 2026-10-30T04:35:13.422501+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

A patch added three English project UI translation strings to en_projects.ts to support moving chats to profiles, including a formatted success message and an empty-profiles fallback. The edit returned success, but lint diagnostics were skipped due to single-file TypeScript limitations.

## Facts
- Patch succeeded on /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en_projects.ts.
- Inserted moveToProfile: 'Move to profile', movedToProfile: name => `Moved to ${name}`, and moveNoProfiles: 'No other profiles' after moveNoProjects.
- Lint was skipped because a project tsconfig.json was detected; single-file tsc cannot resolve project aliases or globals, so the LSP tier or tsc -p tsconfig.json is needed for real diagnostics.

## Concepts
- i18n localization
- TypeScript translation strings
- desktop app UI

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en_projects.ts`

_Importance: 4 · Confidence: 1_
