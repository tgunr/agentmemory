---
type: FileRead
title: Apple Notes osascript editing and token verification reference
description: Reference doc for editing Apple Notes via AppleScript and checking HuggingFace token status
resource: agentmemory://observation/obs_mubdq6g0_2fb703c8b5cc
tags: ["AppleScript Notes automation", "osascript", "RTFD note editing", "body versus plaintext", "API token validation", "apple-mcp limitations", "fileread"]
timestamp: 2026-09-21T15:07:44.539898+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 3
confidence: 1
---
# Summary

The agent read a reference file containing working AppleScript templates for updating Apple Notes without using fragile UI automation. The guidance emphasizes editing note body HTML instead of read-only plaintext, validating tokens through HuggingFace's whoami endpoint, and using return values to confirm that a script actually matched a note.

## Facts
- The file documents verified osascript templates for editing Apple Notes by exact note name; note body is HTML, not plaintext.
- On RTFD notes, plaintext is read-only; setting plaintext throws and is swallowed by try, so edits must target body.
- A replaceString helper uses text item delimiters for substring replacement; the script returns edited note names, and an empty return means no note matched.
- The edit script is run with osascript /tmp/fix.applescript and is expected to print comma-separated edited note names.
- A debug AppleScript lists note names containing a substring so the exact name of n can be confirmed before editing.
- Token validation uses curl against https://huggingface.co/api/whoami-v2 with a Bearer token; HTTP 200 means valid and 401 means dead.
- apple-mcp notes tool is read-only with search, list, and create only; it has no edit or delete capability.
- computer_use typing into Notes contaminated an unrelated selected note, so UI editing should be avoided in favor of osascript; if typing is necessary, re-read the note immediately.
- The user HuggingFace Token note is stale and flagged as replaced by HUGGINGFACE_TOKENS; a token in that note was dead with HTTP 401, while another token was valid.

## Concepts
- AppleScript Notes automation
- osascript
- RTFD note editing
- body versus plaintext
- API token validation
- apple-mcp limitations

## Files
- `references/osascript-templates.md`
- `/Users/davec/.hermes/skills/apple/apple-notes/references/osascript-templates.md`

_Importance: 3 · Confidence: 1_
