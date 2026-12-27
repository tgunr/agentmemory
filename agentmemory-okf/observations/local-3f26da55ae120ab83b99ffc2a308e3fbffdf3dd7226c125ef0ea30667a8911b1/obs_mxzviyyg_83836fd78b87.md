---
type: CommandRun
title: Himalaya email INBOX search via terminal
description: Ran himalaya envelope search on default account INBOX after 2026-12-19 excluding root and davec
resource: agentmemory://observation/obs_mxzviyyg_83836fd78b87
tags: ["email search", "himalaya CLI", "IMAP envelope search", "commandrun"]
timestamp: 2026-12-23T08:31:36.568945+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 3
confidence: 1
---
# Summary

The terminal executed a himalaya CLI envelope search against the default email account's INBOX, filtering for messages after December 19, 2026 while excluding senders root and davec. The command completed successfully and returned a formatted table of roughly 15 emails with IDs, subjects, senders, dates, and sizes.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -m INBOX --page-size 30 'after 2026-12-19 and not from root and not from davec'
- Status: ok, duration 2682ms, no error
- Returned a table of ~15 emails with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Sample senders: Harbor Freight, Aikido Security, Houston Chronicle, Readwise, Chase, Public Surplus, D-Wave, USAA, Robinhood
- Task ID: cron:4146a8cc1cca:6f68a8f2bc234c149e0a4f5e5853cdd6

## Concepts
- email search
- himalaya CLI
- IMAP envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
