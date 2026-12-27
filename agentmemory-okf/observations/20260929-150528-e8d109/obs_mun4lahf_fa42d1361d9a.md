---
type: CommandRun
title: Read i18n English locale strings from desktop app
description: Lines 3183-3207 of en.ts via hermes_tools.read_file
resource: agentmemory://observation/obs_mun4lahf_fa42d1361d9a
tags: ["i18n", "TypeScript locale file", "UI string localization", "hermes_tools.read_file", "commandrun"]
timestamp: 2026-09-29T20:25:14.064598+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

Read a slice of the English i18n translation file for the Hermes desktop app. The excerpt covers device installation prompts, project switcher labels, session count pluralization helpers, and remote host override strings. This is routine inspection of localization content with no code changes made.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Offset 3183, limit 25; lines 3183-3207 displayed
- Content includes installDeviceDesc, installDeviceConfirm, connectExistingInstead strings
- projectSwitcher section with title, allProjects, newProject keys
- Pluralization functions for unread, needsInput, working session counts
- remoteOverride section with menuItem, badge, title, description keys
- Execution succeeded with exit code 0; 1158 bytes captured

## Concepts
- i18n
- TypeScript locale file
- UI string localization
- hermes_tools.read_file

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 2 · Confidence: 1_
