---
type: Error
title: Write blocked: stale file content guardrail
description: write_file refused to overwrite mail-triage-state.json without prior full read
resource: agentmemory://observation/obs_my2pbf53_ef2218e446da
tags: ["stale write protection", "file overwrite guardrail", "mail-triage-state.json", "error"]
timestamp: 2026-12-25T08:01:05.127797+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 5
confidence: 1
---
# Summary

A write_file call to update the Hermes mail triage state JSON was rejected by a safety guardrail because the task had not performed a full read of the existing file first. The system refuses stale overwrites to prevent losing concurrent changes; the caller must reload current contents via read_file, merge the intended update, and retry, or use patch for small targeted edits.

## Facts
- Tool: write_file targeting /Users/davec/.hermes/mail-triage-state.json
- Error: stale_write_blocked — file exists but task never read its full current content
- Required action: read_file every page, merge changes, then write_file again; or use patch for targeted edits
- Blocked content was mail triage state JSON with last_run_utc, scored_candidates, newest_ids for iCloud and Gmail accounts
- File was NOT modified

## Concepts
- stale write protection
- file overwrite guardrail
- mail-triage-state.json

## Files
- `/Users/davec/.hermes/mail-triage-state.json`

_Importance: 5 · Confidence: 1_
