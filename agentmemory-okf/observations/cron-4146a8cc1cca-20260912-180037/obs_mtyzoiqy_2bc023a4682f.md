---
type: CommandRun
title: List Himalaya Envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtyzoiqy_2bc023a4682f
tags: ["IMAP", "CLI", "himalaya", "envelope list", "commandrun"]
timestamp: 2026-09-12T23:01:18.435874+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_180037
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account since 2026-09-12. The command returned several IMAP-related warnings from the client, and while it successfully executed, no email entries were displayed in the resulting table.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-12
- IMAP warnings detected regarding missing text in imap_codec and missing UNSEEN OK response
- HIGHESTMODSEQ is 15435359
- The output returned an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP
- CLI
- himalaya
- envelope list

_Importance: 2 · Confidence: 1_
