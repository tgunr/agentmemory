---
type: Error
title: Stale write blocked on email-inbox-triage state file
description: write_file refused to overwrite existing state file without a prior full read
resource: agentmemory://observation/obs_my0ncvip_8387c6ba73c6
tags: ["stale write protection", "email inbox triage", "cron state persistence", "error"]
timestamp: 2026-12-23T21:30:41.425079+00:00
source: agentmemory
session_id: local-e73b1a14e49b74d34b77b14bc9c4114cefbb5860490d933e4962b17a8e51efa4
importance: 4
confidence: 1
---
# Summary

A cron task's write_file call to update the email-inbox-triage state file was refused by the stale-write guard because the file already existed and had not been fully read in this task. The attempted content captured a completed triage run with no qualifying messages. No state was changed; the file must be re-read in full before retrying the write or a patch must be used.

## Facts
- Tool write_file attempted to overwrite /Users/davec/.hermes/cron/email-inbox-triage.state.json
- Write was blocked because the file exists and was never fully read in this task (stale_write_blocked: true)
- The file was NOT modified
- Attempted content recorded a run at 2026-12-23T21:30:00Z (15:30 CST) scanning 13 messages across default (davec@mac.com) and gmail (davec@carltontc.com) accounts
- Highest IDs seen: default 370108, gmail 114967; 0 qualified messages; all scored 1/5
- Recovery: read the file fully (all pages), merge changes, then write_file; or use patch for targeted edit

## Concepts
- stale write protection
- email inbox triage
- cron state persistence

## Files
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`

_Importance: 4 · Confidence: 1_
