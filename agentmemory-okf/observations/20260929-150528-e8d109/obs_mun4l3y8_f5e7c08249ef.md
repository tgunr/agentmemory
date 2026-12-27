---
type: file_edit
title: Failed patch on en.ts i18n file due to whitespace mismatch
description: post_tool_call hook for patch tool on desktop app i18n file
resource: agentmemory://observation/obs_mun4l3y8_f5e7c08249ef
tags: ["i18n localization", "patch file editing", "whitespace mismatch", "English localization file", "file_edit"]
timestamp: 2026-09-29T20:25:05.597967+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

A patch attempt to modify the English i18n localization file failed because the old_string did not match the actual file content, likely due to whitespace or blank line differences around the unread function. The tool warned this is the 7th consecutive failure on this file and suggested stopping variations, instead recommending a fresh file read, a more unique anchor string, or full file replacement via write_file.

## Facts
- Patch operation failed on /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Error: "Could not find a match for old_string in the file"
- Old_string attempted to replace projectSwitcher block plus unread function with projectSwitcher block plus status object
- Actual file shows projectSwitcher at lines 3191-3195, unread at 3198, followed by needsInput and working functions at 3199-3201
- This is failure #7 patching this specific file
- File was last read with offset/limit pagination (partial view)
- Hint advises re-reading file fresh, using longer unique old_string with context, or write_file replacement

## Concepts
- i18n localization
- patch file editing
- whitespace mismatch
- English localization file

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 5 · Confidence: 1_
