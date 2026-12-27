---
type: Error
title: Stale write blocked on email-triage-lastrun.txt
description: write_file attempted to overwrite without prior full read
resource: agentmemory://observation/obs_my2pbf5g_0f8174d2be5d
tags: ["stale write protection", "file write safety", "cron job", "email triage", "error"]
timestamp: 2026-12-25T08:01:05.140384+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 5
confidence: 1
---
# Summary

A write_file call tried to overwrite /Users/davec/.hermes/email-triage-lastrun.txt with a timestamp but was blocked by stale-write protection because the task never read the file's current content. The write was rejected and the file remains unchanged; the agent must read the file fully, merge the change, and retry, or use patch for a targeted edit.

## Facts
- Tool: write_file on /Users/davec/.hermes/email-triage-lastrun.txt
- Attempted content: "2026-12-25T08:00:00Z\n"
- Error: stale_write_blocked=true; file was NOT modified
- Reason: task had not read the file's full current content before writing
- Duration: 34ms; task_id: cron:4146a8cc1cca:d6f482df14584e0b82c8064fd45df3f5

## Concepts
- stale write protection
- file write safety
- cron job
- email triage

## Files
- `/Users/davec/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
