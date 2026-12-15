---
type: CommandRun
title: List email envelopes using himalaya
description: Executing himalaya envelope list command
resource: agentmemory://observation/obs_mttwejvi_3f1297a5cf0a
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-09T09:30:43.605492+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_043011
importance: 2
confidence: 1
---
# Summary

The user ran a command to list email envelopes for the current date using the himalaya CLI. The output displays a single email from Quora Digest and several IMAP protocol warnings related to imap_codec and imap_client.

## Facts
- Command: himalaya envelope list --account default date 2026-09-09
- Found one email with ID 112131 from Quora Digest
- IMAP warnings present regarding missing 'text' fields and HIGHESTMODSEQ status

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- imap_codec

_Importance: 2 · Confidence: 1_
