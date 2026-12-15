---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying default account for envelopes on 2026-09-10
resource: agentmemory://observation/obs_mtv8n9bt_2c3f0b6d3429
tags: ["IMAP protocol", "email envelopes", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T08:01:11.409353+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_030046
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the Himalaya CLI. While the command executed, the logs indicate several IMAP protocol warnings/errors related to response rectification and missing untagged responses.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP warnings detected regarding missing text in imap_codec and unsolicited HIGHESTMODSEQ response
- IMAP client reported missing required UNSEEN OK untagged response during select task
- The output shows an empty or partially formatted table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- email envelopes
- imap_codec
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
