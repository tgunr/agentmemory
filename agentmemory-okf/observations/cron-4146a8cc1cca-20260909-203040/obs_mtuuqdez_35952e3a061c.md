---
type: CommandRun
title: List email envelopes via himalaya
description: Querying email accounts for recent messages
resource: agentmemory://observation/obs_mtuuqdez_35952e3a061c
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-10T01:31:42.046821+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_203040
importance: 3
confidence: 1
---
# Summary

The user ran a himalaya command to list recent email envelopes from the default account. The output shows a list of recent emails and several IMAP protocol warnings in the logs.

## Facts
- Command executed: himalaya envelope list --account default -s 100 date 2026-09-09
- IMAP warnings observed regarding missing text and unsolicited HIGHESTMODSEQ responses
- Retrieved multiple email IDs, including 112150 (E2E Run failed) and several Netdata Cloud alerts

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- imap_codec

## Files
- `N/A`

_Importance: 3 · Confidence: 1_
