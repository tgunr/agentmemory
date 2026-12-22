---
type: file_edit
title: Add projectSwitcher translations to English i18n file
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
resource: agentmemory://observation/obs_munz06sh_d3b972c98935
tags: ["i18n translation files", "TypeScript type checking", "Translations type", "file_edit"]
timestamp: 2026-09-30T10:36:37.598783+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 5
confidence: 1
---
# Summary

A patch inserted a new projectSwitcher translation object into the English i18n file between the profile failure messages and the modelAssignment block. The edit succeeded but triggered a TypeScript error because 'projectSwitcher' is not a known property in the 'Translations' type, indicating the type definition must be updated to match the new keys.

## Facts
- Added projectSwitcher block with title 'Project', allProjects 'All projects', newProject 'New project…'
- Inserted between profile error messages and modelAssignment section at line ~3345
- LSP error: 'projectSwitcher' does not exist in type 'Translations' [2353]
- Edit succeeded despite the TypeScript type error

## Concepts
- i18n translation files
- TypeScript type checking
- Translations type

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 5 · Confidence: 1_
