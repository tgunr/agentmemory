---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email envelopes for the current date via terminal
resource: agentmemory://observation/obs_mtts4ugk_0268b32467b5
tags: ["IMAP protocol", "CLI envelope listing", "imap_codec", "himalaya", "commandrun"]
timestamp: 2026-09-09T07:31:12.301636+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_023053
importance: 2
confidence: 1
---
# Summary

The user ran a command to list email envelopes for the specified date using the himalaya CLI. The output shows several IMAP protocol warnings but prepares a table structure for displaying email metadata.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-09
- IMAP warnings detected regarding missing text in response and unsolicited HIGHESTMODSEQ status
- The command output format includes a table with headers: ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- CLI envelope listing
- imap_codec
- himalaya

_Importance: 2 · Confidence: 1_
