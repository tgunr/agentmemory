---
type: file_edit
title: Added toggleSessionContext translation key to English i18n file
description: hermes-agent desktop app English locale file
resource: agentmemory://observation/obs_muo80mhw_a27fe30dff48
tags: ["i18n localization", "translation keys", "Hermes desktop app", "file_edit"]
timestamp: 2026-09-30T14:48:54.496905+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A patch operation inserted a new English translation string `toggleSessionContext: 'Session context'` into the desktop app's i18n locale file, placing it between the `toggleProject` and `cacheHitRateTitle` keys. This extends the English localization with a session context toggle label for the UI.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts via patch tool
- Added line `toggleSessionContext: 'Session context',` after `toggleProject: 'Project',` around line 4747
- Patch succeeded; lint skipped because project tsconfig.json prevents per-file tsc diagnostics
- Resolved path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts

## Concepts
- i18n localization
- translation keys
- Hermes desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 5 · Confidence: 1_
