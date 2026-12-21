---
type: CommandRun
title: Failed patch to add toggleProject translation key
description: i18n/en.ts - old_string did not match file contents
resource: agentmemory://observation/obs_mun4fhoe_c364bbf3d830
tags: ["i18n", "localization", "patch", "translation keys", "commandrun"]
timestamp: 2026-09-29T20:20:43.446411+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A patch operation attempted to insert a new i18n translation key toggleProject after toggleWorkspace in the English locale file, but failed because the exact old_string did not match the file contents. The system suggested alternative matching sections and warned that the file was previously read as a partial view, meaning the search context may have been incomplete.

## Facts
- Patch attempted on /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Intended to add toggleProject: 'Project', after toggleWorkspace: 'Workspace',
- Patch failed: Could not find a match for old_string in the file
- File line 4686 shows toggleWorkspace: 'Workspace', without toggleProject following it
- Warning: file was last read with offset/limit pagination (partial view)

## Concepts
- i18n
- localization
- patch
- translation keys

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 4 · Confidence: 1_
