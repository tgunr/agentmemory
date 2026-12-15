---
type: CommandRun
title: List Himalaya email envelopes
description: Using himalaya CLI to query email envelopes for 2026-09-10
resource: agentmemory://observation/obs_mtvyco96_9fc201060a1c
tags: ["IMAP protocol", "email envelope", "untagged response", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T20:00:47.550656+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_150016
importance: 3
confidence: 1
---
# Summary

The user ran the himalaya CLI to list email envelopes for a specific date. The output shows several IMAP protocol warnings regarding missing untagged responses and rectified text fields, but successfully displays a table of recent emails.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-10
- IMAP client warnings detected: imap_codec missing text and imap_client missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15425043
- Retrieved 10 recent email envelopes ranging from ID 112156 to 112165

## Concepts
- IMAP protocol
- email envelope
- untagged response
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
