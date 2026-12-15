---
type: CommandRun
title: List Himalaya envelopes
description: Querying mail envelopes for a specific date via terminal
resource: agentmemory://observation/obs_mtz88bi8_5e0b6971ad3b
tags: ["IMAP protocol", "himalaya mail client", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-13T03:00:39.081311+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_220014
importance: 2
confidence: 1
---
# Summary

The user attempted to list mail envelopes for the default account on 2026-09-13. While the command succeeded, the IMAP client reported several warnings during the connection and selection process.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-13
- IMAP client warnings observed regarding missing text and unsolicited HIGHESTMODSEQ status
- The command output contains a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya mail client
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
