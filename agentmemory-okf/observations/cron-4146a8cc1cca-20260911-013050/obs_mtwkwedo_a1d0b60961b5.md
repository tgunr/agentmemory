---
type: CommandRun
title: List Himalaya envelopes
description: Querying imap envelopes for the default account
resource: agentmemory://observation/obs_mtwkwedo_a1d0b60961b5
tags: ["IMAP protocol", "himalaya cli", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-11T06:31:59.430513+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_013050
importance: 2
confidence: 1
---
# Summary

The user attempted to list IMAP envelopes using the himalaya CLI tool. The command executed successfully but returned only warning logs and an empty table, indicating no envelopes were found after the specified timestamp.

## Facts
- Command: himalaya envelope list --account default after 2026-09-11
- Output contains IMAP protocol warnings regarding missing text and untagged responses
- HIGHESTMODSEQ is reported as 15425912
- The command returned an empty table header, suggesting no recent envelopes matched the criteria

## Concepts
- IMAP protocol
- himalaya cli
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
