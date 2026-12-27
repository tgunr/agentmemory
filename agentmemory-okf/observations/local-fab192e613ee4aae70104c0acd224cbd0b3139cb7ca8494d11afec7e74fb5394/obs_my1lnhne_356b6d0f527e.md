---
type: Error
title: Stale write blocked for mail-triage-state.json
description: write_file rejected because task never read full current file content
resource: agentmemory://observation/obs_my1lnhne_356b6d0f527e
tags: ["stale write protection", "file write safety", "mail triage state", "cron task", "error"]
timestamp: 2026-12-24T13:30:43.610405+00:00
source: agentmemory
session_id: local-fab192e613ee4aae70104c0acd224cbd0b3139cb7ca8494d11afec7e74fb5394
importance: 5
confidence: 1
---
# Summary

A write_file operation targeting /Users/davec/.hermes/mail-triage-state.json was blocked by the system's stale-write protection. Because the current task context never read the file's full contents, the system refused to overwrite disk data with a potentially stale conversation copy. No changes were made; the agent must read the file completely, merge intended updates, and rewrite, or prefer patch for targeted edits.

## Facts
- write_file to /Users/davec/.hermes/mail-triage-state.json was rejected with is_error: true
- Reason: file exists on disk but this task has not seen its full current content (never read, patched without prior full read, or only redacted/partial view)
- stale_write_blocked: true; the file was NOT modified
- Required remediation: read_file every page, merge the change, then write_file again; or use patch for targeted edits
- Blocked content was a cron mail triage state update (himalaya v2.1.0 IMAP, iCloud davec@mac.com + Gmail davec@carltontc.com)
- Task ID: cron:4146a8cc1cca:b7bbd7fcde284e80928180eee0157094

## Concepts
- stale write protection
- file write safety
- mail triage state
- cron task

## Files
- `/Users/davec/.hermes/mail-triage-state.json`

_Importance: 5 · Confidence: 1_
