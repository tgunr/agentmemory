---
type: CommandRun
title: Himalaya IMAP send fails: Folder doesn't exist
description: Terminal command attempted to send backup-check email via himalaya template send
resource: agentmemory://observation/obs_mtojbncz_7ecb67a09a6c
tags: ["himalaya email client", "IMAP send failure", "Folder doesn't exist", "commandrun"]
timestamp: 2026-09-05T15:25:42.254080+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

A terminal command constructed an email file at /tmp/him-final.eml and piped it into himalaya template send to deliver a backup status notification. The IMAP send failed because the target folder does not exist on the server, returning exit code 1. This matters because automated backup alerting via himalaya is currently broken due to a missing or misconfigured IMAP folder.

## Facts
- Command created /tmp/him-final.eml with Subject: hermes final test 10:31 and body: Backup check PASSED. Tank ONLINE. Offsite OK.
- Command: himalaya template send < /tmp/him-final.eml
- Error: cannot add IMAP message / cannot resolve IMAP task / unexpected NO response: Folder doesn't exist. (Failure)
- Warning: IMAP BINARY extension not supported, using fallback
- Exit code rc=1
- Suggested flags: --debug for spantrace, --trace for verbose backtrace

## Concepts
- himalaya email client
- IMAP send failure
- Folder doesn't exist

## Files
- `/tmp/him-final.eml`

_Importance: 5 · Confidence: 1_
