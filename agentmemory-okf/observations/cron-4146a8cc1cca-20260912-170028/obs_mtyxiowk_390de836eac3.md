---
type: CommandRun
title: List email envelopes via himalaya
description: Querying the default account for today's messages
resource: agentmemory://observation/obs_mtyxiowk_390de836eac3
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-12T22:00:47.239557+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_170028
importance: 3
confidence: 1
---
# Summary

The user ran a terminal command to list recent email envelopes using the himalaya CLI. The output shows several system alerts and administrative emails, while also revealing some IMAP protocol warnings from the client.

## Facts
- Command executed: himalaya envelope list --account default date "$(date -u +%Y-%m-%d)"
- IMAP warnings present regarding missing 'text' fields and unsolicited HIGHESTMODSEQ responses
- Recent emails include E2E install failures, Netdata Cloud system alerts, and OpenAI billing notifications
- Current date in command context is 2026-09-12

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

_Importance: 3 · Confidence: 1_
