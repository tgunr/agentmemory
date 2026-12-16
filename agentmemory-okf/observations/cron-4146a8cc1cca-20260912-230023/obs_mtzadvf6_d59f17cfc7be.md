---
type: CommandRun
title: List Himalaya envelopes
description: Running himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtzadvf6_d59f17cfc7be
tags: ["IMAP protocol", "CLI envelope listing", "imap_codec", "unsolicited response", "commandrun"]
timestamp: 2026-09-13T04:00:57.414325+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_230023
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The output shows several IMAP protocol warnings but successfully returns the start of a formatted table.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-13
- IMAP warnings detected regarding missing text and unsolicited HIGHESTMODSEQ status
- The command output includes a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- CLI envelope listing
- imap_codec
- unsolicited response

_Importance: 2 · Confidence: 1_
