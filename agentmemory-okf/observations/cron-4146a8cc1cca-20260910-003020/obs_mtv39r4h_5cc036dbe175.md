---
type: CommandRun
title: List Himalaya envelopes
description: Executing himalaya envelope list command
resource: agentmemory://observation/obs_mtv39r4h_5cc036dbe175
tags: ["IMAP protocol", "CLI envelope listing", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T05:30:43.211289+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_003020
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The command executed successfully but produced several IMAP protocol warnings during the retrieval process.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP client reported warnings regarding missing text rectification and unsolicited HIGHESTMODSEQ status
- The output table header for ID, FLAGS, SUBJECT, FROM, and DATE was successfully generated

## Concepts
- IMAP protocol
- CLI envelope listing
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
