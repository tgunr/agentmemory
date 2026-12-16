---
type: CommandRun
title: List Himalaya envelopes
description: Executing command to list email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtv7kia2_dac1c458cc0f
tags: ["IMAP protocol", "CLI envelope listing", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T07:31:03.430198+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_023040
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account on a specific date. The command returned several IMAP protocol warnings but successfully initialized the output table.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP client warnings detected regarding missing text and untagged responses
- HIGHESTMODSEQ is 15421033
- The output table header is present but contains no data rows in the snippet

## Concepts
- IMAP protocol
- CLI envelope listing
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
