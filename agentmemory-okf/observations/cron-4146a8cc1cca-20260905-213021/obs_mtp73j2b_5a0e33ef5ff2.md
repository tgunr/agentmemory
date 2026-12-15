---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email list for 2026-09-06 using himalaya CLI
resource: agentmemory://observation/obs_mtp73j2b_5a0e33ef5ff2
tags: ["IMAP protocol", "CLI email client", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-06T02:31:14.235703+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_213021
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. While the command completed successfully, the output shows IMAP protocol warnings and an empty result set for the requested date.

## Facts
- Command executed: himalaya envelope list --account default 'date 2026-09-06'
- IMAP warnings detected regarding missing text in codec and unsolicited HIGHESTMODSEQ status
- The command returned an empty table for the specified date

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- imap_codec

_Importance: 2 · Confidence: 1_
