---
type: CommandRun
title: Extracted i18n English strings for project switcher and remote override
description: sed command read lines 3188-3210 from en.ts
resource: agentmemory://observation/obs_mun4nczx_907b3a8942eb
tags: ["i18n translation files", "pluralization functions", "TypeScript object literals", "commandrun"]
timestamp: 2026-09-29T20:26:50.633276+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

A terminal command extracted a slice of the English i18n file to inspect translation strings. The output shows UI labels for project switching, session status messages with count-based pluralization, and remote host connection configuration text. This is relevant for understanding the application's internationalization structure and user-facing copy.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Command: sed -n '3188,3210p' extracted lines 3188-3210
- Exit code: 0, no error
- projectSwitcher section contains title, allProjects, and newProject keys
- status section contains unread, needsInput, and working pluralization functions
- remoteOverride section contains menuItem, badge, title, description, urlLabel, urlPlaceholder, urlInvalid, and tokenLabel keys

## Concepts
- i18n translation files
- pluralization functions
- TypeScript object literals

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
