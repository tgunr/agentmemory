---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Cron task enumerating recent Gmail messages
resource: agentmemory://observation/obs_mxwpvphv_73ab82d8c94b
tags: ["himalaya CLI email client", "Gmail envelope listing", "cron scheduled task", "commandrun"]
timestamp: 2026-12-21T03:30:14.611140+00:00
source: agentmemory
session_id: local-78e5e04e6b967e4707fe13bf413b6fe54cba7cd0d1a588c2c8cdf7c2d4f80e5d
importance: 3
confidence: 1
---
# Summary

A scheduled cron task used the himalaya CLI email client to list the 15 most recent Gmail envelopes. The command returned successfully with a formatted table of email metadata including flags, subjects, senders, dates, and sizes, showing a mix of personal threads and newsletter/digest emails from December 20, 2026.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 with 120s timeout
- Command completed successfully in 807ms, task ID cron:4146a8cc1cca:6ad98ac0abee47f1b82fef8ac9aa9fcf
- Output is a table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE; messages dated 2026-12-20
- Notable senders include davec@mac.com (multiple Re: Hermes Agent threads), Nextdoor Local News, Quora Digest, MyMiniFactory, Kilo Code
- Output was piped through tail -30 and truncated in the observation

## Concepts
- himalaya CLI email client
- Gmail envelope listing
- cron scheduled task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
