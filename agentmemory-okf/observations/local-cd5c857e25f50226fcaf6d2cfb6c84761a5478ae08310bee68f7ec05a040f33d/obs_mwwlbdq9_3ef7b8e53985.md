---
type: CommandRun
title: Search for overlay-gaps and i18n references
description: Searching for configuration and localization files in desktop app
resource: agentmemory://observation/obs_mwwlbdq9_3ef7b8e53985
tags: ["i18n", "localization", "internationalization", "overlay-gaps", "commandrun"]
timestamp: 2026-11-25T20:42:45.441255+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

Executed grep commands to locate usage of "overlay-gaps" and "i18n". Found that overlay-gaps is primarily located within i18n-related files and identified the i18n key management script.

## Facts
- The term "overlay-gaps" is present in src/i18n/overlay-completeness.test.ts, src/i18n/ru.ts, src/i18n/ar_settings.ts, and src/i18n/ja.ts
- package.json contains an i18n:keys script: "node scripts/i18n-keys.mjs"
- The search was conducted within the desktop application directory

## Concepts
- i18n
- localization
- internationalization
- overlay-gaps

## Files
- `apps/desktop/src/i18n/overlay-completeness.test.ts`
- `apps/desktop/src/i18n/ru.ts`
- `apps/desktop/src/i18n/ar_settings.ts`
- `apps/desktop/src/i18n/ja.ts`
- `apps/desktop/package.json`
- `apps/desktop/scripts/i18n-keys.mjs`

_Importance: 3 · Confidence: 1_
