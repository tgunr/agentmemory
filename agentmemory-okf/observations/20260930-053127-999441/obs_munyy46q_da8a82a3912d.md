---
type: CommandRun
title: i18n profile strings and modelAssignment type inspected
description: Ran sed and grep on English i18n file and TypeScript types file in hermes-agent desktop app
resource: agentmemory://observation/obs_munyy46q_da8a82a3912d
tags: ["i18n localization", "TypeScript type definitions", "profile management", "commandrun"]
timestamp: 2026-09-30T10:35:00.899399+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 3
confidence: 1
---
# Summary

Inspected English localization strings for profile management in the Hermes desktop app and located the modelAssignment type definition in the TypeScript i18n types file. The strings cover profile CRUD operations and SOUL.md save/load functionality, while modelAssignment appears at line 2821 of types.ts. This information supports understanding how profile-related UI text and type definitions are structured.

## Facts
- Command executed: sed lines 3340-3352 of apps/desktop/src/i18n/en.ts followed by grep for modelAssignment and status in apps/desktop/src/i18n/types.ts
- English i18n strings include: newNameLabel 'New name', renaming 'Renaming...', created 'Profile created', renamed 'Profile renamed', deleted 'Profile deleted', setupCopied 'Setup command copied', soulSaved 'SOUL.md saved', and multiple failure messages for load/delete/copy/save/create operations
- grep found modelAssignment at line 2821 in apps/desktop/src/i18n/types.ts
- Exit code was 0 with no error

## Concepts
- i18n localization
- TypeScript type definitions
- profile management

## Files
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`

_Importance: 3 · Confidence: 1_
