---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtz89mc0_e43aeb37dceb
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-13T03:01:39.786088+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_220014
importance: 2
confidence: 1
---
# Summary

The user attempted to list recent email envelopes using the himalaya CLI. The command returned several IMAP protocol warnings, but the resulting list of envelopes was empty.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-13
- Output shows IMAP warnings regarding missing text rectification and untagged status responses
- HIGHESTMODSEQ is 15435567
- The envelope table returned is empty (only headers present)

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
