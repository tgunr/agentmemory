---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Running himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtv5f7p2_5a98e840e8c3
tags: ["IMAP protocol", "email envelope", "himalaya cli", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T06:30:57.197115+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_013030
importance: 2
confidence: 1
---
# Summary

The user attempted to list the last 50 email envelopes for a specific date using the Himalaya CLI. The command executed successfully but returned no email records, and the logs showed several IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default -s 50 date 2026-09-10
- The output contains warnings regarding imap_codec and imap_client tasks
- The command returned an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE
- Unsolicited HIGHESTMODSEQ 15421002 was received from the IMAP server

## Concepts
- IMAP protocol
- email envelope
- himalaya cli
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
