---
type: CommandRun
title: i18n en.ts marker verification script
description: Python check for translation keys and statusbar items in English locale file
resource: agentmemory://observation/obs_mun5b25g_bd95c9f107fa
tags: ["i18n", "localization", "TypeScript translation file", "internacionalización", "commandrun"]
timestamp: 2026-09-29T20:45:16.321235+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

A Python script scanned the English i18n translation file for five specific markers to verify the presence of projectSwitcher, toggleProject, status blocks, and use-statusbar-items entries. Three markers were found while two statusbar-related markers were missing, suggesting incomplete i18n configuration for the project switcher in the statusbar.

## Facts
- File checked: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- projectSwitcher block top-level: OK
- toggleProject copy: OK
- status block top-level: OK
- project-switcher in use-statusbar-items: MISSING
- toggleLabel in use-statusbar-items: MISSING
- Exit code: 0, no errors

## Concepts
- i18n
- localization
- TypeScript translation file
- internacionalización

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 5 · Confidence: 1_
