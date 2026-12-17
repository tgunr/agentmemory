---
type: CommandRun
title: List Himalaya email envelopes
description: Querying imap envelopes for a specific date
resource: agentmemory://observation/obs_mto4is8j_fd2695a9cf87
tags: ["IMAP", "email envelope", "CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-05T08:31:20.943442+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_033016
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for August 30, 2026, using the himalaya CLI. The command returned successfully but the resulting table was empty, indicating no envelopes were found for that date.

## Facts
- Command executed: himalaya envelope list --account default date 2026-08-30
- The command returned an empty table for the specified date
- IMAP client logs show warnings regarding missing text and untagged responses (HIGHESTMODSEQ)

## Concepts
- IMAP
- email envelope
- CLI
- imap_codec

_Importance: 2 · Confidence: 1_
