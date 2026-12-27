---
type: Error
title: Write blocked: stale file content refusal
description: write_file to email-inbox-triage.state.json rejected because file was never fully read
resource: agentmemory://observation/obs_my3syotf_efbdd59ac1aa
tags: ["stale write protection", "file state merge before overwrite", "read-before-write safety guard", "error"]
timestamp: 2026-12-26T02:30:55.779766+00:00
source: agentmemory
session_id: local-5e7a988530450fb04763acfd0e4f0a75396ea98cd6163a8d83ecc71f47fad983
importance: 5
confidence: 1
---
# Summary

A write_file call to /Users/davec/.hermes/cron/email-inbox-triage.state.json was blocked by the system's stale-write protection. The file already exists on disk but the current task context has not read its full contents, so overwriting it would risk losing unrelated changes. No modifications were made; the agent must read the file completely, merge the intended update, and either rewrite or use patch for a targeted edit.

## Facts
- Tool: write_file on /Users/davec/.hermes/cron/email-inbox-triage.state.json
- Status: error, stale_write_blocked: true
- File exists but task has not seen its full current content; write refused to prevent overwriting with stale data
- File was NOT modified
- Targeted content was email triage state JSON with last_run_utc, accounts_checked, message IDs, and run note
- Required remediation: read file fully via read_file, merge changes, then retry write_file or use patch for targeted edits

## Concepts
- stale write protection
- file state merge before overwrite
- read-before-write safety guard

## Files
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`

_Importance: 5 · Confidence: 1_
