---
type: CommandRun
title: Himalaya email search executed across two accounts
description: Searched emails after 2026-12-22 on default and gmail accounts via himalaya CLI
resource: agentmemory://observation/obs_my2fn5s3_1b10e908bbcb
tags: ["Email CLI", "himalaya", "IMAP email search", "commandrun"]
timestamp: 2026-12-25T03:30:16.707313+00:00
source: agentmemory
session_id: local-0f3ce969269ef78c6f2fb8ba1da721a8b651d7f73f7924d97a895420ed2c8abc
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to search for messages received after December 22, 2026, across two accounts (default and gmail). The command completed successfully in 4761ms, returning a formatted table of email metadata including subjects, senders, dates, and sizes, though the output was truncated before showing all results.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -s 50 "after 2026-12-22"
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -s 50 "after 2026-12-22"
- Status: ok, no error, duration 4761ms
- Result table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Emails dated primarily 2026-12-24 from senders including Robinhood, PayPal, USAA, Apple, Uber, Instagram, Polymaker
- Output truncated before displaying all results
- Tool call ID: call_7d824333cd98a27beab3a623
- Task ID: cron:4146a8cc1cca:993223f027ff47558c0ca6bbd0eec05a

## Concepts
- Email CLI
- himalaya
- IMAP email search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
