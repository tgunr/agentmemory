---
type: CommandRun
title: List Himalaya envelopes
description: Querying encrypted envelopes for a specific date range
resource: agentmemory://observation/obs_mtr6wpib_1310d207486d
tags: ["himalaya encryption", "IMAP protocol", "envelope management", "commandrun"]
timestamp: 2026-09-07T12:01:28.353205+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_070027
importance: 3
confidence: 1
---
# Summary

The user executed a command to list encrypted envelopes within a specific timeframe. The command returned one envelope while also outputting several IMAP-related warnings from the underlying client.

## Facts
- Command used: himalaya envelope list --account default
- Date range: 2026-09-06 to 2026-09-08
- One envelope found with ID 112095
- Envelope subject: "Why did the Yamato only shoot down 10 planes before sinking when it had 162 AA guns excluding escorts?"
- IMAP client warnings occurred during the process regarding missing text and unsolicited HIGHESTMODSEQ responses

## Concepts
- himalaya encryption
- IMAP protocol
- envelope management

## Files
- `None`

_Importance: 3 · Confidence: 1_
