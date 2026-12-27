---
type: CommandRun
title: Himalaya email envelope list executed via terminal
description: Cron task listed 20 email envelopes using himalaya CLI
resource: agentmemory://observation/obs_mxyruc52_d5a3a04fc7b5
tags: ["himalaya CLI", "email envelope listing", "cron automation", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T14:00:42.230498+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list 20 email envelopes from the default account, succeeding in 1064ms. The output displays message metadata including subjects, senders, dates, and sizes, suggesting an automated cron job monitoring or archiving email headers.

## Facts
- Tool: terminal, command: himalaya envelope list -a default -s 20 -w 180
- Task ID: cron:a9b330e497a5:4cf19a76c317435c8b99f6b4851fbc1c
- Tool call ID: call_7e13b8a199e840a5aea41d4d8c731027
- Duration: 1064ms, status: ok, no error
- Output is an ASCII table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Emails from senders including Tangle, USPS Informed Delivery, Robinhood, Cron, Readwise, D-Wave, USAA, TikTok Shop
- Dates range from 2026-12-22 07:04 to 13:48 across multiple timezones
- Email sizes range from 12.82 KiB to 1.94 MiB

## Concepts
- himalaya CLI
- email envelope listing
- cron automation
- terminal command execution

## Files
- `himalaya`

_Importance: 3 · Confidence: 1_
