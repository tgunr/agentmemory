---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes for 2026-09-11 using himalaya CLI
resource: agentmemory://observation/obs_mtx20z3h_a013e24f6ad0
tags: ["IMAP protocol", "himalaya CLI", "envelope listing", "imap_codec", "commandrun"]
timestamp: 2026-09-11T14:31:26.368820+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_093059
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. While the command executed successfully, the output shows IMAP protocol warnings and an empty list of messages for the requested date.

## Facts
- Command used: himalaya envelope list --account default -- date 2026-09-11
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ responses
- The command returned an empty table header for the specified date

## Concepts
- IMAP protocol
- himalaya CLI
- envelope listing
- imap_codec

_Importance: 2 · Confidence: 1_
