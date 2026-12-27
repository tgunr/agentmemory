---
type: Error
title: Failed patch: i18n en.ts old_string not found
description: Patch to /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts failed on attempt #3
resource: agentmemory://observation/obs_mun4hscg_1e408deb221c
tags: ["i18n", "translation file", "patch failure", "string replacement", "error"]
timestamp: 2026-09-29T20:22:30.587900+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A patch operation attempted to add a projectSwitcher i18n block after connectExistingInstead in the English translation file, but failed because the old_string anchor was not found. This is the third consecutive failure patching this file, likely because the file was previously read with pagination and the current content differs from what the patch expected.

## Facts
- Target file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- old_string did not match any content in the file; patch returned success: false
- This is failure #3 patching this specific file
- File was previously read with offset/limit pagination (partial view), so content may differ from expected
- Hint suggests re-reading file fresh, using a longer/more unique old_string, or using write_file to replace the entire file

## Concepts
- i18n
- translation file
- patch failure
- string replacement

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 4 · Confidence: 1_
