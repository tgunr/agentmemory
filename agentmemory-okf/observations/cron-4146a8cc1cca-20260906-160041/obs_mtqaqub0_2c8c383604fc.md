---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtqaqub0_2c8c383604fc
tags: ["IMAP protocol", "CLI envelope listing", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-06T21:01:06.914644+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_160041
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for the current date. The command returned no results, although several IMAP protocol warnings were logged during the process.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-06
- IMAP warnings present: missing text in imap_codec and missing UNSEEN OK response
- HIGHESTMODSEQ is 15408308
- The command returned an empty table (no envelopes found for the specified date)

## Concepts
- IMAP protocol
- CLI envelope listing
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
