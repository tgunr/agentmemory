---
type: Error
title: Stale write blocked on email triage state file
description: write_file refused to overwrite /Users/davec/.hermes/cron/email-inbox-triage.state.json without full prior read
resource: agentmemory://observation/obs_mxzsat4i_74d4a750f716
tags: ["stale write protection", "file write conflict", "email state tracking", "cron state management", "error"]
timestamp: 2026-12-23T07:01:16.914047+00:00
source: agentmemory
session_id: local-b5e1b352a374ba4b12b770a67f314fe29046730228ccabaf511521482485a949
importance: 5
confidence: 1
---
# Summary

A write_file call to update the Hermes email inbox triage state file was rejected by the system's stale-write protection. The file already exists on disk but the current task had not read its full contents, so the write was blocked to prevent overwriting unseen changes. The caller must read the entire file, merge the intended updates, and retry write_file, or use patch for targeted edits instead.

## Facts
- write_file attempted to update email-inbox-triage.state.json with run data from 2026-12-23 01:00 CST
- Operation blocked by stale write protection; file exists but was not fully read in current task
- File was NOT modified; write_file returned stale_write_blocked: true
- Required action: read full file contents, merge changes, then write_file again or use patch for targeted edits
- Content included last_run_utc, accounts_checked, highest_id_seen for default and gmail, messages scanned, qualified count, and notes

## Concepts
- stale write protection
- file write conflict
- email state tracking
- cron state management

## Files
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`

_Importance: 5 · Confidence: 1_
