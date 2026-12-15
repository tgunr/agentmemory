---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying IMAP envelopes using the himalaya CLI
resource: agentmemory://observation/obs_mttt8xow_263c159cfb3b
tags: ["IMAP protocol", "CLI tool", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-09T08:02:22.731707+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_030058
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list recent email envelopes in JSON format via the Himalaya CLI. The output contains several IMAP protocol warnings related to untagged responses and missing text fields, alongside the list of recent email metadata.

## Facts
- Command used: himalaya envelope list --account default -o json "order by date desc"
- IMAP warnings detected: imap_codec::response rectified missing text; imap_client::tasks::resolver received unsolicited HIGHESTMODSEQ; imap_client::tasks::tasks::select missing UNSEEN OK untagged response
- Recent emails include subjects from Anker support, Kilo (substack), Quora, and GitHub notifications

## Concepts
- IMAP protocol
- CLI tool
- email envelope
- himalaya

## Files
- `None`

_Importance: 3 · Confidence: 1_
