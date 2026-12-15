---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email account for recent messages
resource: agentmemory://observation/obs_mty7t8hv_fa634e702e4b
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-12T10:01:09.180020+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_050051
importance: 2
confidence: 1
---
# Summary

The user listed the recent email envelopes using the himalaya CLI tool. The output shows some IMAP protocol warnings (missing text and unsolicited status responses) but successfully displays recent email metadata.

## Facts
- Command executed: himalaya envelope list --account default
- Date of query: 2026-09-12
- IMAP warnings present regarding missing text and HIGHESTMODSEQ unsolicited responses
- Recent emails found with IDs 112191, 112192, and 112193

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- imap_codec

_Importance: 2 · Confidence: 1_
