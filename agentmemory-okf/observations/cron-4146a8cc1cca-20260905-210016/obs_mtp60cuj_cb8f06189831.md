---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email envelopes for 2026-09-07 using himalaya CLI
resource: agentmemory://observation/obs_mtp60cuj_cb8f06189831
tags: ["IMAP protocol", "CLI envelope listing", "himalaya", "commandrun"]
timestamp: 2026-09-06T02:00:46.596999+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_210016
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The command returned several IMAP protocol warnings but successfully initiated the table display for the requested envelopes.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-07
- IMAP warnings detected regarding missing text in response and unsolicited HIGHESTMODSEQ status
- Output includes a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- CLI envelope listing
- himalaya

_Importance: 2 · Confidence: 1_
