---
type: file_edit
title: Remove toggleProject i18n key from en.ts
description: Cleaned up unused locale entry in desktop app
resource: agentmemory://observation/obs_muo86pqa_ddfef0db8977
tags: ["i18n", "locale cleanup", "file_edit"]
timestamp: 2026-09-30T14:53:38.622708+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 0.9
---
# Summary

Deleted the now-unused `toggleProject` translation key from the English locale file. This likely follows removal or renaming of the corresponding UI toggle.

## Facts
- Removed line `toggleProject: 'Project',` from /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Edit located near line 4749, within the toggle* label block

## Concepts
- i18n
- locale cleanup

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 0.9_
