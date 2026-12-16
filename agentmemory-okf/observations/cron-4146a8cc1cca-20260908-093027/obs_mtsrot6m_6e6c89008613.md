---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying imap envelopes using the himalaya CLI
resource: agentmemory://observation/obs_mtsrot6m_6e6c89008613
tags: ["IMAP protocol", "CLI email client", "envelope listing", "imap_codec", "commandrun"]
timestamp: 2026-09-08T14:30:57.976476+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_093027
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the most recent email envelopes from the default account using the himalaya tool. The output shows both IMAP protocol warnings and a formatted table of recent emails, useful for identifying recent notifications or build failures.

## Facts
- Command used: himalaya envelope list --account default
- The command encountered IMAP warnings regarding missing text in responses and unsolicited HIGHESTMODSEQ status
- Retrieved 10 recent email entries with IDs ranging from 112098 to 112116
- Emails include subjects related to build failures (tgunr/warp, tgunr/hermes-agent) and general news

## Concepts
- IMAP protocol
- CLI email client
- envelope listing
- imap_codec

_Importance: 2 · Confidence: 1_
