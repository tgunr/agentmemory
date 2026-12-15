---
type: CommandRun
title: List Himalaya envelopes
description: Executing imap command via himalaya CLI
resource: agentmemory://observation/obs_mty2ftfq_5b402dcf63bd
tags: ["IMAP protocol", "email envelopes", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-12T07:30:45.055252+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_023025
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The command returned several IMAP protocol warnings but successfully initialized the table output for the envelope list.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-12
- The output includes IMAP protocol warnings regarding missing text and untagged responses
- HIGHESTMODSEQ is reported as 15432163
- The command output includes a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- email envelopes
- himalaya CLI
- imap_codec

_Importance: 3 · Confidence: 1_
