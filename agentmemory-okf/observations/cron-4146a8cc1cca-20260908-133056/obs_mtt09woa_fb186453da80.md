---
type: CommandRun
title: List email envelopes via himalaya
description: Using himalaya CLI to fetch recent email messages
resource: agentmemory://observation/obs_mtt09woa_fb186453da80
tags: ["IMAP protocol", "CLI email client", "email envelope", "imap_client", "commandrun"]
timestamp: 2026-09-08T18:31:19.205593+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_133056
importance: 3
confidence: 1
---
# Summary

The user listed recent email envelopes using the himalaya CLI. The output shows a list of recent subjects and IDs, though it also reveals several IMAP protocol warnings in the logs.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-08
- Found 4 recent emails with IDs 112121, 112120, 112119, and 112112
- IMAP client warnings observed regarding missing 'text' and unsolicited 'HIGHESTMODSEQ' responses

## Concepts
- IMAP protocol
- CLI email client
- email envelope
- imap_client

_Importance: 3 · Confidence: 1_
