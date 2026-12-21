---
type: CommandRun
title: Explored i18n en.ts top-level keys and status location
description: Searched apps/desktop/src/i18n/en.ts in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_munywxcr_0601687054a0
tags: ["i18n translation file", "JSON/YAML key nesting", "apps/desktop/src/i18n/en.ts", "commandrun"]
timestamp: 2026-09-30T10:34:05.401079+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 3
confidence: 1
---
# Summary

The user ran a terminal command to inspect the structure of the English i18n translation file. They listed all top-level keys to understand the file organization and specifically determined that line 3231 (status) falls within the profiles section rather than being a standalone top-level key.

## Facts
- Command listed all top-level keys in en.ts with their starting line numbers
- 39 top-level keys were found, ranging from externalOpenFailed (line 6) to onboarding (line 4445)
- Line 3231 contains status: {, which is nested under the profiles top-level key starting at line 3193
- status is not a top-level key at line 3231; it appears inside profiles alongside installDeviceConfirm and connectExistingInstead

## Concepts
- i18n translation file
- JSON/YAML key nesting
- apps/desktop/src/i18n/en.ts

## Files
- `apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
