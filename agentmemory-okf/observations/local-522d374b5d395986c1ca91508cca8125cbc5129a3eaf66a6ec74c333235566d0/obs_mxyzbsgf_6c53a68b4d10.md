---
type: CommandRun
title: Listed Gmail email envelopes via himalaya CLI
description: Ran himalaya envelope list --account gmail --page-size 25, piped through head -60
resource: agentmemory://observation/obs_mxyzbsgf_6c53a68b4d10
tags: ["himalaya email CLI", "email envelope listing", "Gmail account access", "commandrun"]
timestamp: 2026-12-22T17:30:13.839290+00:00
source: agentmemory
session_id: local-522d374b5d395986c1ca91508cca8125cbc5129a3eaf66a6ec74c333235566d0
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya email CLI to list envelopes (headers only) from a Gmail account, limiting output to 60 lines. The command completed successfully in 881ms, returning a table of recent emails including Hermes Agent thread replies, Plex sign-in notifications, and newsletter-style messages. This is a read-only mail inspection with no modifications to the mailbox.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2&>1 | head -60
- Tool: terminal, status: ok, duration: 881ms, no error
- Task ID: cron:4146a8cc1cca:1828b38e02244bdf84b95446e4fb8262
- Output is a table of email headers with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample senders include davec@mac.com (Hermes Agent replies), Thingiverse, Kilo, VoIP.ms, Plex, Makera, Quora
- Emails dated 2026-12-22 across multiple timezones (-06:00, +00:00, -05:00)

## Concepts
- himalaya email CLI
- email envelope listing
- Gmail account access

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
