---
type: CommandRun
title: Search recent email envelopes with Himalaya
description: Queried default and gmail accounts for mail after 2026-12-22
resource: agentmemory://observation/obs_my0trxvi_2e6622f0f626
tags: ["Himalaya CLI", "email envelope search", "cron task", "commandrun"]
timestamp: 2026-12-24T00:30:22.014463+00:00
source: agentmemory
session_id: local-8fe6fa57f67e143c77cb2e6ce8a4e54bdc35656957a8f1a81c054324395a2e52
importance: 4
confidence: 1
---
# Summary

The command fetched recent email envelope metadata for the default and gmail accounts using Himalaya. Both searches completed successfully and saved JSON results to temporary files for later processing.

## Facts
- Command ran successfully with exit code 0 for both accounts.
- Searched Himalaya envelopes with a limit of 200 and query "after 2026-12-22".
- Wrote default account results to /tmp/hz-default.json (42278 bytes).
- Wrote gmail account results to /tmp/hz-gmail.json (9874 bytes).
- No stderr output or errors were reported.

## Concepts
- Himalaya CLI
- email envelope search
- cron task

## Files
- `/tmp/hz-default.json`
- `/tmp/hz-gmail.json`

_Importance: 4 · Confidence: 1_
