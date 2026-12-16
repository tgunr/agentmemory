---
type: CommandRun
title: List Himalaya envelopes
description: Querying recent envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtyq0cx3_dd064bdccb33
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_client", "commandrun"]
timestamp: 2026-09-12T18:30:34.595808+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_133002
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account for the current date. The command returned IMAP protocol warnings from the imap_client crate, suggesting minor synchronization or response irregularities, but successfully returned the table structure.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-12
- Output shows IMAP warnings regarding missing text and untagged status responses
- HIGHESTMODSEQ is 15433982
- The list table header was generated but contains no data rows in the tail output

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_client

_Importance: 2 · Confidence: 1_
