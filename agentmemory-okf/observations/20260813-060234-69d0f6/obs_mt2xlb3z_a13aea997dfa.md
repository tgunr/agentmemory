---
type: file_write
title: AppleScript written to sanitize Notes API tokens
description: post_tool_call hook for write_file to /tmp/fix_notes.applescript
resource: agentmemory://observation/obs_mt2xlb3z_a13aea997dfa
tags: ["AppleScript", "Notes app automation", "token sanitization", "API key remediation", "file_write"]
timestamp: 2026-08-21T12:34:11.702345+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 6
confidence: 1
---
# Summary

A security remediation AppleScript was created at /tmp/fix_notes.applescript. It automates the Notes app to sanitize two notes: stripping a token string from KILO_API_KEY and marking HUGGINGFACE_CSM_TOKEN as dead/expired in HUGGINGFACE_TOKENS. The file was written successfully (1260 bytes, verified), with linting skipped due to no available .applescript linter.

## Facts
- AppleScript file written to /tmp/fix_notes.applescript (resolved: /private/tmp/fix_notes.applescript), 1260 bytes, verified true
- Script defines a replaceString handler using AppleScript text item delimiters for global string replacement
- Targets Notes app notes named "KILO_API_KEY" and "HUGGINGFACE_TOKENS", iterating every note with try/error handling
- Removes "HUGGINGFACE_TOKENS" from body of KILO_API_KEY note; appends " [DEAD/EXPIRED 401 - do not use]" to "HUGGINGFACE_CSM_TOKEN" in HUGGINGFACE_TOKENS note
- Returns a list of edited note names; lint skipped because no linter exists for .applescript files

## Concepts
- AppleScript
- Notes app automation
- token sanitization
- API key remediation

## Files
- `/tmp/fix_notes.applescript`

_Importance: 6 · Confidence: 1_
