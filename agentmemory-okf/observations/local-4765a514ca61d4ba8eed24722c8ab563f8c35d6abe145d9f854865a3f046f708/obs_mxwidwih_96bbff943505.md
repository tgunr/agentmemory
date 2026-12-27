---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account with page size 50
resource: agentmemory://observation/obs_mxwidwih_96bbff943505
tags: ["himalaya CLI", "Gmail", "email envelope listing", "terminal command", "commandrun"]
timestamp: 2026-12-21T00:00:26.585670+00:00
source: agentmemory
session_id: local-4765a514ca61d4ba8eed24722c8ab563f8c35d6abe145d9f854865a3f046f708
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list the 50 most recent Gmail email envelopes using the himalaya CLI client. The command succeeded, returning a table of email metadata including subjects, senders, dates, and sizes for messages received on December 20, 2026.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 50 2>&1 | tail -60
- Tool: terminal, duration 3418 ms, status ok, no error
- Task ID: cron:4146a8cc1cca:508608e10dde40638b524ef6505b1b36
- Tool call ID: call_f78e7b07bfb7f5f6fb642872
- Output shows email envelopes with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Sample emails include subjects from Nextdoor Local News, davec@mac.com (Re: Hermes Agent), Quora Digest, MyMiniFactory, Kilo Code, Trending on Nextdoor, History
- Dates range from 2026-12-20 08:31-06:00 to 2026-12-20 23:40+00:00

## Concepts
- himalaya CLI
- Gmail
- email envelope listing
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
