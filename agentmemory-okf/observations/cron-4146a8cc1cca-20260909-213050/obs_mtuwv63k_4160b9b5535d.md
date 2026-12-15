---
type: CommandRun
title: List Himalaya envelopes
description: Querying IMAP envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtuwv63k_4160b9b5535d
tags: ["IMAP protocol", "himalaya CLI", "envelope listing", "imap_codec", "commandrun"]
timestamp: 2026-09-10T02:31:25.083891+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_213050
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account on 2026-09-10. The command succeeded but returned warnings regarding IMAP protocol responses and showed no email entries in the table.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-10
- Received IMAP warning: missing UNSEEN OK untagged response
- Received HIGHESTMODSEQ 15420971
- The command output returned an empty table structure for the specified date

## Concepts
- IMAP protocol
- himalaya CLI
- envelope listing
- imap_codec

_Importance: 3 · Confidence: 1_
