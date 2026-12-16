---
type: CommandRun
title: List email envelopes via Himalaya
description: Executing himalaya envelope list to inspect recent messages
resource: agentmemory://observation/obs_mtyko9qc_d3d154be8f68
tags: ["IMAP protocol", "email envelope", "CLI", "himalaya", "commandrun"]
timestamp: 2026-09-12T16:01:12.510318+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_110040
importance: 2
confidence: 1
---
# Summary

The user listed the 20 most recent email envelopes using the Himalaya CLI. The output shows several system alerts (Netdata) and CI/CD failure notifications (hermes-agent), alongside some IMAP protocol warnings.

## Facts
- Command: himalaya envelope list --account default -s 20
- IMAP warnings detected: missing 'text' in imap_codec and missing UNSEEN OK response
- Recent messages include alerts from Netdata Cloud, Google, and Dave Carlton
- HIGHESTMODSEQ is 15433657

## Concepts
- IMAP protocol
- email envelope
- CLI
- himalaya

_Importance: 2 · Confidence: 1_
