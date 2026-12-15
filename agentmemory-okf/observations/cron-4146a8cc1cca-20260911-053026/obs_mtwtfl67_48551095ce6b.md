---
type: CommandRun
title: List Himalaya IMAP envelopes
description: Running himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtwtfl67_48551095ce6b
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "imap_client", "commandrun"]
timestamp: 2026-09-11T10:30:51.625511+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_053026
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes for a specific date using the himalaya CLI. The output shows successful retrieval of recent emails despite several IMAP protocol warnings from the client.

## Facts
- Command: himalaya envelope list --account default date 2026-09-11
- Retrieved two email envelopes: ID 112175 (Quora Digest) and ID 112174 (Quora Suggested Spaces)
- IMAP client warnings observed regarding missing text and unsolicited HIGHESTMODSEQ status

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- imap_client

_Importance: 2 · Confidence: 1_
