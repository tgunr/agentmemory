---
type: CommandRun
title: List email envelopes with himalaya
description: Using himalaya CLI to list recent emails
resource: agentmemory://observation/obs_mtyjlefg_0e35179ec46a
tags: ["IMAP protocol", "email client CLI", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-12T15:30:59.013859+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_103035
importance: 2
confidence: 1
---
# Summary

The user ran the himalaya CLI to inspect email envelopes for the current date. The output shows several IMAP protocol warnings during the connection but successfully displays a table of recent email metadata.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-12
- IMAP warnings present regarding missing text in responses and untagged HIGHESTMODSEQ status
- Retrieved email IDs range from 112193 to 112202
- Subjects include security alerts, Netdata Cloud monitoring alerts, and Quora digests

## Concepts
- IMAP protocol
- email client CLI
- himalaya
- imap_codec

_Importance: 2 · Confidence: 1_
