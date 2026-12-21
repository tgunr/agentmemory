---
type: file_write
title: AppleScript to sanitize Hugging Face tokens in macOS Notes
description: Wrote /tmp/fix_notes2.applescript
resource: agentmemory://observation/obs_mt2xou6v_08dc2b9cfbd9
tags: ["AppleScript", "macOS Notes automation", "credential sanitization", "text item delimiters", "file_write"]
timestamp: 2026-08-21T12:36:56.402060+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 5
confidence: 1
---
# Summary

A write_file operation created an AppleScript at /tmp/fix_notes2.applescript that automates cleanup of Hugging Face credentials stored in macOS Notes. The script strips a stray token identifier from the KILO_API_KEY note and marks an expired/dead Hugging Face token in the HUGGINGFACE_TOKENS note as unusable, returning which notes were modified.

## Facts
- AppleScript written to /tmp/fix_notes2.applescript, resolved to /private/tmp/fix_notes2.applescript, 1174 bytes, verified
- Script defines replaceString handler using AppleScript text item delimiters for string substitution
- Targets Notes.app notes named "KILO_API_KEY" and "HUGGINGFACE_TOKENS"
- Removes stray "HUGGINGFACE_TOKENS" string from KILO_API_KEY note body
- Replaces expired Hugging Face token in HUGGINGFACE_TOKENS note with "[DEAD/EXPIRED 401 - do not use]" placeholder
- Returns list of edited note names; linter skipped for .applescript files

## Concepts
- AppleScript
- macOS Notes automation
- credential sanitization
- text item delimiters

## Files
- `/tmp/fix_notes2.applescript`

_Importance: 5 · Confidence: 1_
