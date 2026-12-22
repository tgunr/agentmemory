---
type: CommandRun
title: List recent emails via himalaya CLI
description: terminal command executed successfully
resource: agentmemory://observation/obs_mxxrdzbh_d168d7f39a50
tags: ["himalaya email CLI", "envelope list", "terminal command", "commandrun"]
timestamp: 2026-12-21T21:00:12.941303+00:00
source: agentmemory
session_id: local-1b52d22b09d20c1b083db8a84bb53d4ce7bdb20707546bdcd3c5f54f071d06c1
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya email CLI to list recent envelopes from the default account with a page size of 25. The command completed successfully and returned a formatted table of messages received on 2026-12-21, showing subjects, senders, dates, and sizes. The output was truncated after several rows, so not all 25 messages are visible.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 2&>1 | tail -40
- Status: ok, duration 1497 ms, task ID cron:4146a8cc1cca:3ef5e8829ec443608eca230626f8ff30
- Output is a table of email envelopes with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Emails dated 2026-12-21 from senders including FedEx, Amazon, Etsy, Firecore, Robinhood Credit Card, Optery, and others
- Visible email IDs range from approximately 369882 to 369910; output was truncated

## Concepts
- himalaya email CLI
- envelope list
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
