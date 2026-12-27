---
type: CommandRun
title: Fixed i18n object ordering and indentation in en.ts
description: Terminal Python script replaced a localized i18n block in the desktop app English translations.
resource: agentmemory://observation/obs_mun4ypc8_ccf589bd92f4
tags: ["TypeScript i18n", "translation object formatting", "object key reordering", "Python file edit", "commandrun"]
timestamp: 2026-09-29T20:35:39.846548+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A terminal-based Python edit was run to correct the structure and formatting of an i18n object in the desktop app's English translation file. The script replaced the matched block and confirmed success with "fixed" and exit code 0.

## Facts
- Target file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Python script matched an exact existing snippet containing connectExistingInstead, projectSwitcher, status, and remoteOverride keys.
- Replacement moved projectSwitcher after status and corrected indentation; script printed "fixed" and exited with code 0.
- No error or fallback path output was reported.

## Concepts
- TypeScript i18n
- translation object formatting
- object key reordering
- Python file edit

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 4 · Confidence: 1_
