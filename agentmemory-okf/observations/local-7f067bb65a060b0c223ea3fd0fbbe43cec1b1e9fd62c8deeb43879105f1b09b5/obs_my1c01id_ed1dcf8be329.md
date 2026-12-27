---
type: CommandRun
title: Himalaya email search across default and gmail accounts
description: Searched INBOX for messages after 2026-12-23 using himalaya CLI
resource: agentmemory://observation/obs_my1c01id_ed1dcf8be329
tags: ["himalaya", "email search CLI", "terminal command", "INBOX enumeration", "commandrun"]
timestamp: 2026-12-24T09:00:33.061466+00:00
source: agentmemory
session_id: local-7f067bb65a060b0c223ea3fd0fbbe43cec1b1e9fd62c8deeb43879105f1b09b5
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email client to fetch recent envelopes from two mail accounts (default and gmail) filtered by date and ordered descending. The command completed successfully with exit code 0, returning a list of email IDs, dates, senders, and subjects from both inboxes.

## Facts
- Tool: terminal; command ran /opt/homebrew/bin/himalaya --json envelope search for accounts "default" and "gmail"
- Search parameters: INBOX, -m 100, after 2026-12-23, order by date desc
- Duration: 2060 ms; exit_code: 0; status: ok; no error
- Default account returned ~14 envelopes including Robinhood, USAA, Softorino, Houston Chronicle, Sanoid/Syncoid monitoring, Affinity, ACME DOLL, Beamer for Mac, and cron job notifications
- Gmail account returned ~3 envelopes including Hermes Agent replies and Quora Digest

## Concepts
- himalaya
- email search CLI
- terminal command
- INBOX enumeration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
