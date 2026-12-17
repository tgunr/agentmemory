---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtwly8gq_cb3bbb4a5a4d
tags: ["IMAP protocol", "himalaya cli", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-11T07:01:24.691452+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_020054
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for the specific date 2026-09-11 using the himalaya CLI. No envelopes were found for this date, and the IMAP connection reported several warnings during the retrieval process.

## Facts
- Command executed: himalaya envelope list -o json --account default -- date 2026-09-11
- The command returned an empty list of envelopes: []
- IMAP warnings present regarding missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15425943

## Concepts
- IMAP protocol
- himalaya cli
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
