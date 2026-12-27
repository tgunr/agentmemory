---
type: Error
title: Stale write blocked on email-inbox-triage.state.json
description: write_file refused to overwrite without prior full read of the existing file
resource: agentmemory://observation/obs_mxzksb7l_6afa15aae2e6
tags: ["stale write protection", "write_file", "cron state file", "Hermes email triage", "error"]
timestamp: 2026-12-23T03:30:56.577123+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 4
confidence: 1
---
# Summary

A write_file call to update the Hermes email inbox triage cron state file was blocked by stale-write protection. Because the current task had not read the file's full existing contents, the system refused to overwrite it to avoid clobbering concurrent disk changes. The caller must reload the current file contents, merge the intended update, and retry, or use patch for a small targeted edit.

## Facts
- Tool: write_file on path /Users/davec/.hermes/cron/email-inbox-triage.state.json
- Error: stale_write_blocked — file exists but task has not seen its full current content
- File was NOT modified; write was refused to prevent data loss from a stale conversation copy
- Task ID: cron:4146a8cc1cca:41e1741f5aa54a09833835770ddfee6a; Tool call ID: call_43f07ef42b32c93bec68c841
- Duration: 15ms; is_error: true
- Attempted content was a JSON cron state update including last_run_utc, accounts_checked, highest_id_seen_default/gmail, and a run note
- Required remediation: read_file the full current content, merge changes, then write_file again, or use patch for targeted edits

## Concepts
- stale write protection
- write_file
- cron state file
- Hermes email triage

## Files
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`

_Importance: 4 · Confidence: 1_
