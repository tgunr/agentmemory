---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email account for messages after 2026-09-09
resource: agentmemory://observation/obs_mtudk3c9_25bbe47df2c6
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-09T17:30:55.588259+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_123022
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the Himalaya CLI for the default account. While the command executed, IMAP protocol warnings were emitted, and no email records were returned in the table.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-09
- IMAP warnings detected: missing text in response and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15420398
- The output contains an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
