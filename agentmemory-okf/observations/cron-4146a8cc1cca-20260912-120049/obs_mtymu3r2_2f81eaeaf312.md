---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying IMAP account using himalaya CLI
resource: agentmemory://observation/obs_mtymu3r2_2f81eaeaf312
tags: ["IMAP", "email client", "MODSEQ", "CLI", "commandrun"]
timestamp: 2026-09-12T17:01:43.929138+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_120049
importance: 2
confidence: 1
---
# Summary

The user listed the most recent email envelopes using the Himalaya CLI. The output shows several system alerts and warnings from the IMAP client implementation, but successfully retrieves a table of recent message IDs, flags, subjects, senders, and dates.

## Facts
- Command executed: himalaya envelope list --account default
- IMAP client warnings detected regarding imap_codec and missing UNSEEN OK untagged responses
- Highest MODSEQ is 15433657
- Recent emails include subjects regarding security alerts, Netdata Cloud alerts, and agent run failures

## Concepts
- IMAP
- email client
- MODSEQ
- CLI

_Importance: 2 · Confidence: 1_
