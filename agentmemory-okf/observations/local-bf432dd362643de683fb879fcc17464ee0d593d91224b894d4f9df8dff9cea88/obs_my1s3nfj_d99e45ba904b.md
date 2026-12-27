---
type: Error
title: Stale write blocked for email-triage-lastrun.txt
description: write_file refused to overwrite an unread existing file
resource: agentmemory://observation/obs_my1s3nfj_d99e45ba904b
tags: ["stale write protection", "file overwrite safety", "error"]
timestamp: 2026-12-24T16:31:15.295709+00:00
source: agentmemory
session_id: local-bf432dd362643de683fb879fcc17464ee0d593d91224b894d4f9df8dff9cea88
importance: 4
confidence: 1
---
# Summary

A cron task tried to update the email triage last-run timestamp file, but the write was blocked by stale-write protection because the existing file content had not been read first. The file remains unchanged and must be read fully or patched before updating.

## Facts
- Tool write_file attempted to write "2026-12-24T16:30:00Z\n" to /Users/davec/.hermes/email-triage-lastrun.txt
- The file already exists and had not been fully read in this task, so the overwrite was blocked
- No modification was made to the file

## Concepts
- stale write protection
- file overwrite safety

## Files
- `/Users/davec/.hermes/email-triage-lastrun.txt`

_Importance: 4 · Confidence: 1_
