---
type: CommandRun
title: List Himalaya email envelopes
description: Querying the default account for messages received today
resource: agentmemory://observation/obs_mty7tf6d_977d5f724ce7
tags: ["CLI email client", "himalaya", "email envelopes", "commandrun"]
timestamp: 2026-09-12T10:01:17.839875+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_050051
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list unread or recent email envelopes using the Himalaya CLI. This allows for inspecting the mailbox content and metadata for the current date.

## Facts
- Command used: himalaya envelope list --account default date $(date -u +%Y-%m-%d)
- Found 3 envelopes for 2026-09-12
- Envelope IDs: 112193, 112192, 112191

## Concepts
- CLI email client
- himalaya
- email envelopes

_Importance: 2 · Confidence: 1_
