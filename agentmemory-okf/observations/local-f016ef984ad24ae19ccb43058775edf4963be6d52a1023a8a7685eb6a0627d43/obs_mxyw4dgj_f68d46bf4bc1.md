---
type: CommandRun
title: Himalaya email envelope search for 2026-12-22
description: Searched default and gmail accounts using himalaya CLI
resource: agentmemory://observation/obs_mxyw4dgj_f68d46bf4bc1
tags: ["himalaya email CLI", "email envelope search", "cron email monitoring", "commandrun"]
timestamp: 2026-12-22T16:00:28.963949+00:00
source: agentmemory
session_id: local-f016ef984ad24ae19ccb43058775edf4963be6d52a1023a8a7685eb6a0627d43
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to search envelope headers for emails dated 2026-12-22 across two accounts (default and gmail). The command succeeded in 2356ms and returned a formatted table of email metadata including subjects, senders, dates, and sizes, though the output was truncated. This appears to be part of a cron-related email monitoring or archiving workflow.

## Facts
- Tool: terminal, duration_ms: 2356, status: ok, is_error: false, error_message: null
- Command set HIMALAYA=/opt/homebrew/bin/himalaya and executed envelope search for date 2026-12-22 on accounts "default" and "gmail"
- Search used page-size 60 with output piped through head -100
- Task ID: cron:4146a8cc1cca:0e8b7edceb8f44a9bb3ebcbfbddbe733; tool_call_id: call_d49059e6173af13c4258e5bd
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample emails included cron syncoid-runner jobs, Harbor Freight newsletter, Houston Chronicle, Readwise, Chase security alert, Public Surplus auction
- Email dates ranged from 2026-12-21 19:10-05:00 to 2026-12-22 08:40+00:00; sizes ranged from 8.43 KiB to 153.40 KiB
- Output was truncated after displaying partial subjects; Gmail account results not fully visible

## Concepts
- himalaya email CLI
- email envelope search
- cron email monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
