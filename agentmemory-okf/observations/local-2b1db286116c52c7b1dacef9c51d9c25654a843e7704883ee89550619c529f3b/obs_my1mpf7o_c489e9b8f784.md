---
type: CommandRun
title: Himalaya email envelope list via terminal
description: Listed Gmail envelopes using himalaya CLI
resource: agentmemory://observation/obs_my1mpf7o_c489e9b8f784
tags: ["Himalaya CLI", "email envelope listing", "terminal command", "IMAP email client", "commandrun"]
timestamp: 2026-12-24T14:00:13.380083+00:00
source: agentmemory
session_id: local-2b1db286116c52c7b1dacef9c51d9c25654a843e7704883ee89550619c529f3b
importance: 3
confidence: 1
---
# Summary

A terminal command ran the Himalaya CLI to list Gmail email envelopes with a page size of 25. The command completed successfully in 1019ms, returning a formatted table of recent emails including subjects, senders, dates, and sizes. This provides a snapshot of the user's Gmail inbox via a command-line email client.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25
- Tool: terminal, status: ok, duration: 1019ms, no error
- Output is a table of email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Visible email IDs range from 114985 down to 114973
- Senders include davec@mac.com (Re: Hermes Agent threads), Quora Digest, MyMiniFactory, Plex, Grok Bot
- Dates are all 2026-12-24 with various timezones (-06:00, +00:00)

## Concepts
- Himalaya CLI
- email envelope listing
- terminal command
- IMAP email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
