---
type: CommandRun
title: Search emails with himalaya CLI after 2026-12-23
description: Terminal command execution via himalaya envelope search
resource: agentmemory://observation/obs_my2un97b_481d1d5ebc98
tags: ["himalaya CLI", "email envelope search", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T10:30:15.383573+00:00
source: agentmemory
session_id: local-965b1cacec3cd861135667010d4c25117802148291f563967792cd08273c4c32
importance: 3
confidence: 1
---
# Summary

A terminal command searched the default email account using himalaya's envelope search for messages after 2026-12-23, limited to 50 results and piped through head -60. The command completed successfully in 1397 ms and returned a table of recent emails from 2026-12-24, including security notifications, receipts, and marketing messages from services like Robinhood, Apple, Uber, and PayPal.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -s 50 after 2026-12-23 2>&1 | head -60
- Tool: terminal, duration: 1397 ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:bb0341360743437da292ad174c79a94f
- Returned ~15+ email envelopes dated 2026-12-24 from senders including Robinhood, PayPal, USAA, Apple, Uber, Instagram, Polymaker
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE; output was truncated

## Concepts
- himalaya CLI
- email envelope search
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
