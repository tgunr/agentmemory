---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes for account 'default' on 2026-09-11
resource: agentmemory://observation/obs_mtwgksf3_95dddbc9c59e
tags: ["IMAP protocol", "email envelopes", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-11T04:30:59.290249+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_233032
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI. While the command executed, the output shows several IMAP protocol warnings and an empty table, suggesting either no envelopes exist for that date or there are protocol negotiation issues.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- IMAP warnings detected regarding missing 'text' in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15425912
- The command output includes an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- email envelopes
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
