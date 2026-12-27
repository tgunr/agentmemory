---
type: CommandRun
title: Located showProjects i18n key in Hermes desktop sidebar
description: Grepped desktop source and inspected en.ts around line 3300
resource: agentmemory://observation/obs_mv2p1mze_d8740ace8994
tags: ["i18n localization", "React sidebar", "sessions and projects UI", "aria-label accessibility", "TypeScript translation types", "commandrun"]
timestamp: 2026-10-10T17:54:21.716748+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 2
confidence: 1
---
# Summary

The search identified both UI usage and the localization contract for the showProjects label in the Hermes desktop chat sidebar. This matters before changing the label or toggle behavior because the same key must remain present in the TypeScript i18n type and locale files.

## Facts
- Search ran in ~/.hermes/hermes-agent/apps/desktop/src and found showProjects usages in app/chat/sidebar/index.tsx lines 1891 and 1893: a Tip label and aria-label both use s.showProjects.
- app/chat/sidebar/sessions-section.tsx lines 484 and 489 contain a const showProjectsSkeleton and an early conditional use of it.
- i18n/en.ts line 3312 defines showProjects as 'Show projects', adjacent to showSessions, groupAriaGrouped, groupAriaUngrouped, and related sidebar labels.
- i18n/types.ts line 2898 declares showProjects: string, confirming it is part of the translation type.
- Localized showProjects strings exist in de.ts:3749, es.ts:3743, zh.ts:3213, fr.ts:3758, ar_chrome.ts:215, ru.ts:2611, zh-hant_chrome.ts:106, and ja.ts:2347.

## Concepts
- i18n localization
- React sidebar
- sessions and projects UI
- aria-label accessibility
- TypeScript translation types

## Files
- `./app/chat/sidebar/index.tsx`
- `./app/chat/sidebar/sessions-section.tsx`
- `./i18n/en.ts`
- `./i18n/types.ts`

_Importance: 2 · Confidence: 1_
