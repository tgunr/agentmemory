---
type: CommandRun
title: Himalaya Gmail envelope search for Dec 19-20 2026
description: Terminal command searched gmail account via himalaya CLI
resource: agentmemory://observation/obs_mxw5j5n3_fbc9eebe92c3
tags: ["himalaya CLI", "email envelope search", "terminal command", "Gmail", "commandrun"]
timestamp: 2026-12-20T18:00:36.687448+00:00
source: agentmemory
session_id: local-5e0e7b567c5ee88ecbb7b6ecb1a0a945d56053c2b74b821e8c5b94fb3e7f6316
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search the gmail account for envelopes dated 2026-12-19 or 2026-12-20, returning a formatted table of matching messages. The command completed successfully in 1353ms with no errors, showing multiple emails primarily from 2026-12-20 with subjects, senders, timestamps, and sizes.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -s 100 "date 2026-12-19 or date 2026-12-20" 2>&1
- Status: ok, duration 1353ms, no error
- Task ID: cron:4146a8cc1cca:a7da2d5fc6774e1dba1d8f0394a5c730
- Tool call ID: call_f4b463c720994fab81dc9c8e
- Results table includes columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Matching emails dated 2026-12-20 from senders including Nextdoor, davec@mac.com, History, Quora, Microsoft Rewards, VoIP.ms
- Visible email IDs range from 114795 to 114807 in truncated output

## Concepts
- himalaya CLI
- email envelope search
- terminal command
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
