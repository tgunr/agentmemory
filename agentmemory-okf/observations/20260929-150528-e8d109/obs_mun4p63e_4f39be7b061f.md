---
type: FileRead
title: Read English i18n strings from en.ts
description: Located projectSwitcher and status blocks at index 154664
resource: agentmemory://observation/obs_mun4p63e_4f39be7b061f
tags: ["i18n", "internationalization", "translation strings", "pluralization rules", "fileread"]
timestamp: 2026-09-29T20:28:14.995327+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A Python script searched the English i18n file for a verbatim marker substring and printed the surrounding 500 characters. This confirms the exact structure of the projectSwitcher and status translation keys, including pluralization logic, and surfaced a possible language contamination where remoteOverride.menuItem starts with French text.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Marker found at index 154664: projectSwitcher block with title 'Project', allProjects 'All projects', newProject 'New project…'
- Following status block contains pluralization functions: unread ('1 unread session' / `${count} unread sessions`), needsInput ('1 session needs your answer' / `${count} sessions need your answer`), working ('1 session running' / `${count} sessions running`)
- remoteOverride.menuItem begins with 'Conne' (likely French-translated string leaked into English file)

## Concepts
- i18n
- internationalization
- translation strings
- pluralization rules

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 4 · Confidence: 1_
