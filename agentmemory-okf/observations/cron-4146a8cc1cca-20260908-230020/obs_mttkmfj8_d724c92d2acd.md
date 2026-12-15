---
type: CommandRun
title: List Himalaya envelopes
description: Running imap-based envelope listing for default account
resource: agentmemory://observation/obs_mttkmfj8_d724c92d2acd
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "envelope listing", "commandrun"]
timestamp: 2026-09-09T04:00:55.836185+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_230020
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for the current date using the himalaya CLI. The command returned several IMAP protocol warnings but successfully displayed the table structure, which currently contains no data.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-09
- IMAP warnings present: missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15416348
- Output resulted in an empty table header with no entries

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- envelope listing

_Importance: 2 · Confidence: 1_
