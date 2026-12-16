---
type: CommandRun
title: List Himalaya envelopes
description: Querying mail envelopes via CLI for account 'default'
resource: agentmemory://observation/obs_mtthed6k_51db2391ac17
tags: ["IMAP protocol", "himalaya mail client", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-09T02:30:40.694657+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_213006
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes received since 2026-09-08 using the himalaya CLI. The command output shows several IMAP protocol warnings from imap_codec and imap_client, indicating some untagged response inconsistencies, though the command itself exited successfully.

## Facts
- Command executed: himalaya envelope list --account default after "2026-09-08"
- Command returned IMAP protocol warnings regarding missing text and unsolicited status responses
- HIGHESTMODSEQ is 15416348
- The output table structure is present but contains no message rows in the provided tail

## Concepts
- IMAP protocol
- himalaya mail client
- imap_codec
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
