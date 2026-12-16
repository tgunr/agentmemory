---
type: CommandRun
title: List Himalaya envelopes
description: Querying mail envelopes via CLI
resource: agentmemory://observation/obs_mtwfilzw_30e5b34a508a
tags: ["IMAP protocol", "himalaya cli", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-11T04:01:18.041878+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_230028
importance: 3
confidence: 1
---
# Summary

The user attempted to list mail envelopes created after 2026-09-10 using the Himalaya CLI. The command executed successfully but returned an empty list despite several IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-10
- IMAP client reported warnings regarding missing text and unsolicited status responses
- The HIGHESTMODSEQ is 15425912
- The output returned an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya cli
- email envelope
- imap_codec

_Importance: 3 · Confidence: 1_
