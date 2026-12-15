---
type: CommandRun
title: List Himalaya envelopes
description: Querying IMAP envelopes for account 'default' on 2026-09-11
resource: agentmemory://observation/obs_mtwa59hm_65314fcd8c36
tags: ["IMAP protocol", "himalaya CLI", "envelope listing", "imap_client", "commandrun"]
timestamp: 2026-09-11T01:30:57.221300+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_203005
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI. The output shows several IMAP protocol warnings but no envelope entries were found for the requested date.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- IMAP warnings detected regarding missing 'text' and unsolicited 'HIGHESTMODSEQ' responses
- IMAP client reported a missing required UNSEEN OK untagged response
- The command returned an empty table structure for the specified date

## Concepts
- IMAP protocol
- himalaya CLI
- envelope listing
- imap_client

_Importance: 2 · Confidence: 1_
