---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtsx1y8z_14705ebe5572
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "untagged response", "commandrun"]
timestamp: 2026-09-08T17:01:09.151608+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_120043
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for the current date. The command executed successfully but returned empty results with several IMAP codec and task resolver warnings.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-08
- Output contains IMAP warnings regarding missing text and untagged responses
- HIGHESTMODSEQ is 15414859
- The command returned an empty table structure for the specified date

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- untagged response

_Importance: 2 · Confidence: 1_
