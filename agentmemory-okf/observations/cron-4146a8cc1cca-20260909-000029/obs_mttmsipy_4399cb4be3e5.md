---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mttmsipy_4399cb4be3e5
tags: ["IMAP protocol", "email envelopes", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-09T05:01:39.136197+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_000029
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account created after 2026-09-08. The command executed successfully but yielded no results, showing only the table header and some IMAP codec warnings.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-08
- Output contains IMAP protocol warnings regarding missing text and untagged status responses
- HIGHESTMODSEQ is 15416530
- The command returned an empty table header, indicating no new envelopes found matching the criteria

## Concepts
- IMAP protocol
- email envelopes
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
