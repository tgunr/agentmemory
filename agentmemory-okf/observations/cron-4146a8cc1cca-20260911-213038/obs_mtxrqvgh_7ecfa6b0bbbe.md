---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list command via terminal
resource: agentmemory://observation/obs_mtxrqvgh_7ecfa6b0bbbe
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-12T02:31:25.111611+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_213038
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes received since 2026-09-11 using the himalaya CLI. The command executed successfully but yielded several IMAP protocol warnings and no actual email entries in the resulting table.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-11
- Output contains IMAP warnings regarding missing text and untagged responses
- IMAP HIGHESTMODSEQ is 15432163
- The command returned an empty table structure for the envelope list

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

_Importance: 3 · Confidence: 1_
