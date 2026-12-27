---
type: Error
title: Patch failed due to whitespace mismatch in i18n/en.ts
description: Editing /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
resource: agentmemory://observation/obs_mun4kxp9_7b4790652d6a
tags: ["i18n localization", "string patching", "whitespace mismatch", "error"]
timestamp: 2026-09-29T20:24:57.499353+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

A patch attempt to remove blank lines between the projectSwitcher block and the status.unread function in the English i18n file failed because the exact old_string with its specific whitespace did not match the file content. This marks the sixth consecutive failure editing this file, signaling that the agent should stop retrying variations and instead re-read the file fresh or use a more robust editing approach.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Operation: patch (edit) - status: success=false
- Error: Could not find a match for old_string in the file
- Mismatch cause: extra blank lines between projectSwitcher block and unread line in actual file content
- This is failure #6 patching this file
- Suggested fix: re-read file fresh, use longer/more unique old_string with surrounding context, or use write_file
- Lines around target area: 3191-3201 show projectSwitcher followed by blank lines then unread/needsInput/working functions

## Concepts
- i18n localization
- string patching
- whitespace mismatch

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 5 · Confidence: 1_
