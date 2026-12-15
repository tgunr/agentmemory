---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtvbvc2i_b0c0644a02ff
tags: ["IMAP protocol", "himalaya CLI", "imap_client", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T09:31:27.061351+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_043057
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. While the command executed successfully, the output shows several IMAP protocol warnings and an empty results table, suggesting no emails were found or there were protocol synchronization issues.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP warnings detected: missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15422657
- Output contains an empty table structure for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- imap_client
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
