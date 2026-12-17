---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtejfluq_918001226d14
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-08-29T15:31:05.180017+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_103010
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes using the himalaya CLI for the default account. The output shows several IMAP protocol warnings but successfully returned an empty table structure for the specified date range.

## Facts
- Command: himalaya envelope list --account default after 2026-08-29
- IMAP warnings encountered regarding missing text and unsolicited status responses
- HIGHESTMODSEQ detected: 15374171
- Exit code: 0

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

## Files
- `/Users/davec`

_Importance: 3 · Confidence: 1_
