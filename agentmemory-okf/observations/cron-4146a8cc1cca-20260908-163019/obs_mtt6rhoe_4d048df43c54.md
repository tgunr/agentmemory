---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Querying IMAP account for recent messages
resource: agentmemory://observation/obs_mtt6rhoe_4d048df43c54
tags: ["IMAP", "CLI", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-08T21:32:57.273820+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_163019
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes for the current date using the Himalaya CLI. The output contains several IMAP codec warnings but successfully displays a table of recent emails.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-08
- IMAP warnings detected regarding missing text in responses and HIGHESTMODSEQ status
- Retrieved 6 recent email envelopes including subjects from Kilo, Nextdoor, Maker Forums, Kimi API, and anker support team
- Email IDs range from 112112 to 112124

## Concepts
- IMAP
- CLI
- email envelope
- himalaya

_Importance: 2 · Confidence: 1_
