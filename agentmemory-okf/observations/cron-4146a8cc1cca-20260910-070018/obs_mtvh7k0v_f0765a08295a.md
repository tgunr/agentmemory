---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Running himalaya envelope list for 2026-09-10
resource: agentmemory://observation/obs_mtvh7k0v_f0765a08295a
tags: ["IMAP protocol", "email envelopes", "CLI tool", "himalaya", "commandrun"]
timestamp: 2026-09-10T12:00:55.324736+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_070018
importance: 2
confidence: 1
---
# Summary

The user queried the Himalaya CLI to list email envelopes for the current date. The output shows some IMAP protocol warnings but successfully displays a table of recent messages including subject, sender, and date.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-10
- IMAP warnings present regarding missing text and untagged status responses (HIGHESTMODSEQ)
- Retrieved 3 recent email envelopes: ID 112154 (Anker Support), 112153 (Zoho Billing), and 112152 (Quora Digest)

## Concepts
- IMAP protocol
- email envelopes
- CLI tool
- himalaya

_Importance: 2 · Confidence: 1_
