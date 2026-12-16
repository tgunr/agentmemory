---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtogcbvb_b0261e335120
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-05T14:02:15.181524+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_090055
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account since the current date. While the command executed successfully, the terminal output shows IMAP protocol warnings and an empty results table.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-05
- Output contained IMAP codec warnings regarding missing text and untagged responses
- IMAP HIGHESTMODSEQ is 15402017
- The command returned an empty table structure (header only)

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
