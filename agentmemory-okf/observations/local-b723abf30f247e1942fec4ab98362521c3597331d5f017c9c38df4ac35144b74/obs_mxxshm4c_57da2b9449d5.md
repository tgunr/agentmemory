---
type: CommandRun
title: himalaya CLI lists Gmail All Mail envelopes
description: Terminal command run as part of cron task
resource: agentmemory://observation/obs_mxxshm4c_57da2b9449d5
tags: ["himalaya CLI email client", "Gmail envelope list", "cron task automation", "commandrun"]
timestamp: 2026-12-21T21:31:02.076249+00:00
source: agentmemory
session_id: local-b723abf30f247e1942fec4ab98362521c3597331d5f017c9c38df4ac35144b74
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI email client to list envelope headers from a Gmail account's All Mail mailbox with a page size of 50. The command completed successfully in 1088 ms as part of a cron task, returning a formatted table of recent emails including subjects, senders, dates, and sizes.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail --mailbox "[Gmail]/All Mail --page-size 50
- Task ID: cron:4146a8cc1cca:6516e5d21b29449a8ccc25248cef18ad
- Duration: 1088 ms, status: ok, no error
- Output is a table of email envelopes with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Emails observed from Quora Digest, davec@mac.com, Cron Daemon, Starlink, Google AI Studio, Nextdoor Local News, Link
- Dates shown are 2026-12-21, output was piped through tail -55

## Concepts
- himalaya CLI email client
- Gmail envelope list
- cron task automation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
