---
type: Error
title: Write blocked: stale content protection on mail-triage-state.json
description: write_file refused to overwrite /Users/davec/.hermes/mail-triage-state.json without prior full read
resource: agentmemory://observation/obs_mxw073mf_0f5f5a009d6c
tags: ["stale write blocking", "file write protection", "state file management", "mail triage state", "error"]
timestamp: 2026-12-20T15:31:16.119459+00:00
source: agentmemory
session_id: local-131bae8e8e39e412209b0eb1bc3047d32f56046ec1acece47291d5a454e8b041
importance: 5
confidence: 1
---
# Summary

A write_file call to update the mail triage state JSON was blocked by a safety mechanism that prevents overwriting an existing file with stale or unread content. The system requires reading the file's full current content first, merging changes, then writing; for small edits, patch is preferred. The file remains unmodified on disk.

## Facts
- Tool: write_file on /Users/davec/.hermes/mail-triage-state.json
- Status: error, is_error: true, stale_write_blocked: true
- File was NOT modified
- Reason: task had not seen full current content of the existing file before attempting overwrite
- Task ID: cron:4146a8cc1cca:dfcf1be0915a4cf8a1caa907d5da6cbe
- Attempted content included last_run_utc 2026-12-20T15:30:00Z, prev_last_run_utc 2026-12-20T15:00:00Z, newest_ids, surfaced, recurring_not_resent, last_window_notes
- Duration: 19ms

## Concepts
- stale write blocking
- file write protection
- state file management
- mail triage state

## Files
- `/Users/davec/.hermes/mail-triage-state.json`

_Importance: 5 · Confidence: 1_
