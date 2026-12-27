---
type: CommandRun
title: List Gmail INBOX emails via himalaya CLI
description: Ran himalaya envelope list for gmail account, showing recent INBOX messages
resource: agentmemory://observation/obs_mxwt3xnl_5797cbdba03d
tags: ["himalaya CLI email client", "Gmail IMAP envelope listing", "cron scheduled task", "commandrun"]
timestamp: 2026-12-21T05:00:37.281023+00:00
source: agentmemory
session_id: local-715e281d1d1f07d6f2fee558a2067f39086af1f7eb0539d706a42a7a01b68041
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list the 30 most recent emails in the Gmail INBOX using the himalaya CLI. The command succeeded and returned a table of email headers, dominated by a "Re: Hermes Agent" thread from davec@mac.com plus various newsletters and notifications from 2026-12-20.

## Facts
- Executed: cd ~ && /opt/homebrew/bin/himalaya envelope list --account gmail -m INBOX -s 30 -w 200 2>&1
- Command completed successfully (status: ok, duration: 647ms)
- Task ID: cron:4146a8cc1cca:6ed585e85cde42cca6e8393e5f9f86f6
- Output is a table of email headers: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple emails with subject "Re: Hermes Agent" from davec@mac.com dated 2026-12-20
- Other senders include Nextdoor Local News, Quora Digest, MyMiniFactory, Kilo Code, History, Trending on Nextdoor

## Concepts
- himalaya CLI email client
- Gmail IMAP envelope listing
- cron scheduled task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
