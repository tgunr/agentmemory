---
type: CommandRun
title: Listed emails from iCloud and Gmail via himalaya
description: Cron task queried two email accounts using /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_my3qsmwr_fb360562f2d7
tags: ["himalaya email client", "IMAP email listing", "cron job", "commandrun"]
timestamp: 2026-12-26T01:30:14.139773+00:00
source: agentmemory
session_id: local-0cc4f4330cc735e0efc4dfeffbc8e3cc57774505f26b54a96e725380b117ca1d
importance: 3
confidence: 1
---
# Summary

A terminal command listed up to 30 envelopes from both the default (iCloud) and Gmail accounts using the himalaya email client. The command completed successfully in ~2.1 seconds, returning a table of email headers including ID, subject, sender, date, and size. This appears to be part of a recurring cron task monitoring email across accounts.

## Facts
- Command: himalaya envelope list --account default -s 30 (iCloud) and --account gmail -s 30
- Binary path: /opt/homebrew/bin/himalaya
- Default account is iCloud; second account is Gmail
- Status: ok, duration 2143 ms, no error
- Most recent email: "Went to Walmart on Wednesday" from Trending on Nextdoor, 2026-12-26 01:28+00:00
- Inbox contains cron job notifications, newsletters, and service alerts from 2026-12-25 to 2026-12-26
- Task ID: cron:4146a8cc1cca:5c44cb59299246d0a250aa2c3dc88542

## Concepts
- himalaya email client
- IMAP email listing
- cron job

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
