---
type: CommandRun
title: List Himalaya envelopes
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mtwfi1p7_762d1c7aad7a
tags: ["IMAP protocol", "himalaya CLI", "envelope listing", "imap_codec", "commandrun"]
timestamp: 2026-09-11T04:00:51.736081+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_230028
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes for a specific date using the himalaya CLI. The command returned IMAP protocol warnings and an empty table, indicating no envelopes were found for the requested date or there was a communication hiccup with the IMAP server.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- IMAP warnings present regarding missing text and unsolicited HIGHESTMODSEQ status
- Output contains an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- envelope listing
- imap_codec

_Importance: 3 · Confidence: 1_
