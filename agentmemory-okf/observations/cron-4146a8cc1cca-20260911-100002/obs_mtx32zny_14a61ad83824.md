---
type: CommandRun
title: List Himalaya email envelopes
description: Querying IMAP account for recent email messages
resource: agentmemory://observation/obs_mtx32zny_14a61ad83824
tags: ["IMAP protocol", "email envelope", "CLI email client", "himalaya", "commandrun"]
timestamp: 2026-09-11T15:01:00.042789+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_100002
importance: 3
confidence: 1
---
# Summary

The user executed a command to list the last 20 email envelopes using the Himalaya CLI. The output provides a summary table of recent emails including subject, sender, and date, while also revealing some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default -s 20
- Output shows recent emails with IDs ranging from 112090 to 112168
- IMAP warnings present regarding missing text and unsolicited status responses (HIGHESTMODSEQ)
- Recent senders include Ollama, Dave Carlton, and Zoho Billing

## Concepts
- IMAP protocol
- email envelope
- CLI email client
- himalaya

_Importance: 3 · Confidence: 1_
