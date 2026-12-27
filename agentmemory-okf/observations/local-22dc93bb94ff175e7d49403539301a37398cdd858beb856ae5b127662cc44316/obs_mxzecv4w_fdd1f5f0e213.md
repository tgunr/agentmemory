---
type: CommandRun
title: Himalaya email search for 2026-12-20 via cron task
description: Ran himalaya envelope search command in terminal
resource: agentmemory://observation/obs_mxzecv4w_fdd1f5f0e213
tags: ["email CLI", "himalaya", "cron job", "terminal command", "commandrun"]
timestamp: 2026-12-23T00:30:58.208101+00:00
source: agentmemory
session_id: local-22dc93bb94ff175e7d49403539301a37398cdd858beb856ae5b127662cc44316
importance: 5
confidence: 1
---
# Summary

A terminal command searched the default Himalaya email account for messages dated 2026-12-20 with a page size of 60. The command completed successfully in 1.3 seconds with no errors, returning a truncated table of email headers from that date. The task was triggered as a cron job.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 60 date 2026-12-20 2&>1 | head -40
- Tool: terminal, duration: 1325 ms, status: ok, error_message: null
- Task ID: cron:4146a8cc1cca:46501b5387fc42b2b8a2f51cc8ab2a4f
- Search returned emails dated 2026-12-20, including IDs 369797, 369796, 369799, 369798, 369795, 369804, 369807, 369801, 369813, 369815, 369809, 369808
- Output truncated; table columns include ID, FLAGS, SUBJECT, FROM, DATE, SIZE

## Concepts
- email CLI
- himalaya
- cron job
- terminal command

_Importance: 5 · Confidence: 1_
