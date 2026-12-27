---
type: CommandRun
title: himalaya CLI lists Gmail spam folder emails
description: Cron task enumerates 15 spam messages via terminal
resource: agentmemory://observation/obs_my2pb3tp_eb5287bb97ee
tags: ["himalaya email CLI", "Gmail IMAP spam folder", "cron job", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T08:00:50.461690+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 4
confidence: 1
---
# Summary

A terminal command ran the himalaya email CLI to list 15 messages from the Gmail [Gmail]/Spam folder, completing successfully. The output shows typical spam including promotional emails, phishing attempts, and newsletters from various senders. This appears to be an automated cron job monitoring spam email.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail -m "[Gmail]/Spam" --page-size 15
- Status: ok, exit_code: 0, duration_ms: 826, is_error: false
- Task ID: cron:4146a8cc1cca:d6f482df14584e0b82c8064fd45df3f5
- 15 emails listed with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Spam senders include Reddit, AdultFriendFinder, CashApp Funds Simple Advance, SpeedyLoans, Candy AI, Chime Account Support, CreatorFrames.com
- Emails dated 2026-12-23 to 2026-12-25, sizes ranging from 7.03 KiB to 84.76 KiB

## Concepts
- himalaya email CLI
- Gmail IMAP spam folder
- cron job
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
