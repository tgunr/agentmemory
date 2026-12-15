---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying email history for 2026-09-11
resource: agentmemory://observation/obs_mtxppb4u_b3fe813be534
tags: ["IMAP protocol", "CLI email client", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-12T01:34:12.873421+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_203028
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes from the previous day using the Himalaya CLI. The output contains several IMAP protocol warnings but successfully displays a table of recent email subjects, senders, and timestamps.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- Received IMAP warnings regarding missing text and unsolicited HIGHESTMODSEQ responses
- Identified 5 recent email envelopes with IDs ranging from 112186 to 112190
- Notable emails: [tgunr/hermes-agent] Run failed, Netdata Cloud memory alerts, and Suno notification

## Concepts
- IMAP protocol
- CLI email client
- email envelope
- himalaya

## Files
- `none`

_Importance: 2 · Confidence: 1_
