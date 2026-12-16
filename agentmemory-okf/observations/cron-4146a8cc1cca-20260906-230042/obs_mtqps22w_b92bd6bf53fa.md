---
type: CommandRun
title: List Himalaya envelopes
description: Querying envelopes via CLI after a specific date
resource: agentmemory://observation/obs_mtqps22w_b92bd6bf53fa
tags: ["IMAP protocol", "email envelopes", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-07T04:01:57.888974+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_230042
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the Himalaya CLI for the period after 2026-09-06. While the command executed successfully, it returned an empty list and several IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-06
- Output contained IMAP codec and client warnings regarding missing text and untagged responses
- HIGHESTMODSEQ is 15408576
- The resulting envelope table was empty

## Concepts
- IMAP protocol
- email envelopes
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
