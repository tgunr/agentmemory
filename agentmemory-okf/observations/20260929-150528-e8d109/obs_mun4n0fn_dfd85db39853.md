---
type: CommandRun
title: Inspected projectSwitcher block in English i18n file
description: Searched en.ts for exact bytes around projectSwitcher translation block
resource: agentmemory://observation/obs_mun4n0fn_dfd85db39853
tags: ["i18n", "translation file", "TypeScript", "string localization", "commandrun"]
timestamp: 2026-09-29T20:26:34.353081+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

A Python script was run to locate and print the exact bytes around the projectSwitcher block in the English i18n translation file. The block was found at offset 154664, confirming the structure of translation keys used for project switching in the desktop app. This matters for understanding the localization context around project-related UI strings.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- projectSwitcher block found at byte offset 154664
- Block contains: title: 'Project', allProjects: 'All projects', newProject: 'New project…'
- Adjacent content includes pluralization functions: unread, needsInput, working

## Concepts
- i18n
- translation file
- TypeScript
- string localization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
