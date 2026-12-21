---
type: CommandRun
title: i18n string inspection in Hermes desktop app
description: Terminal command read English translation strings and type definitions
resource: agentmemory://observation/obs_munyy7mc_b1a8fd5d7463
tags: ["i18n", "internationalization", "translation strings", "Hermes desktop app", "commandrun"]
timestamp: 2026-09-30T10:35:05.362118+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 4
confidence: 1
---
# Summary

A terminal command inspected i18n files in the Hermes desktop app. It printed English translation strings for a model selection warning and cron scheduling from en.ts, then confirmed a toggleProject string exists in types.ts at line 3996. This is read-only reconnaissance of internationalization definitions.

## Facts
- Command ran in ~/.hermes/hermes-agent repo
- git show HEAD:apps/desktop/src/i18n/en.ts lines 3350-3358 printed model selection warning strings (confirmTitle, confirmDetail, confirmAction, declined) and cron strings (close, title)
- grep found toggleProject: string at line 3996 in apps/desktop/src/i18n/types.ts
- No modifications were made; exit code 0

## Concepts
- i18n
- internationalization
- translation strings
- Hermes desktop app

## Files
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`

_Importance: 4 · Confidence: 1_
