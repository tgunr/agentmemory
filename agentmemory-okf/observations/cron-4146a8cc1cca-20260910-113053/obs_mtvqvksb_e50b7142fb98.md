---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying mail envelopes for the default account after a specific timestamp
resource: agentmemory://observation/obs_mtvqvksb_e50b7142fb98
tags: ["IMAP protocol", "himalaya CLI", "mail envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-10T16:31:32.586909+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_113053
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for the default account. The command executed successfully but returned no email records in the table, accompanied by several IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-10
- IMAP client encountered warnings regarding missing text in imap_codec and missing UNSEEN status
- HIGHESTMODSEQ is 15424817
- The output returned an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- mail envelope
- imap_codec

_Importance: 3 · Confidence: 1_
