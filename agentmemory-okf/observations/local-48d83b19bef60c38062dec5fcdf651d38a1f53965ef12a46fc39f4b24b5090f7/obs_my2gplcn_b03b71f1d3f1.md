---
type: CommandRun
title: Himalaya email envelope list via terminal
description: Listed recent envelopes from the default mail account
resource: agentmemory://observation/obs_my2gplcn_b03b71f1d3f1
tags: ["himalaya", "email client", "IMAP envelope listing", "terminal command", "commandrun"]
timestamp: 2026-12-25T04:00:09.815502+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list email envelopes from the default account, returning a formatted table of recent messages including system cron reports, newsletters, and personal correspondence. The command completed successfully in 1259 ms with no errors, and output was limited by head -60 before truncation in the observation.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 with stderr redirected and output piped through head -60
- Tool: terminal; status: ok; duration: 1259 ms; no error
- Output rendered an email table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Visible email IDs ranged approximately from 370189 to 370205
- Message sources included Instagram, cron syncoid-runner jobs, Houston Chronicle, ROCKLER, Apple, Polymaker, Etsy, and personal contacts

## Concepts
- himalaya
- email client
- IMAP envelope listing
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
