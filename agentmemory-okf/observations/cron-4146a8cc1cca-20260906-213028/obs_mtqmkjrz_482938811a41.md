---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via CLI for the default account
resource: agentmemory://observation/obs_mtqmkjrz_482938811a41
tags: ["IMAP protocol", "email envelopes", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-07T02:32:08.727523+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_213028
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes received after 2026-09-06 using the himalaya CLI. While the command executed successfully, no envelopes were returned, and the IMAP client emitted several warnings regarding response parsing and untagged status responses.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-06
- The command returned an empty list table (no envelopes found)
- IMAP warnings detected: missing text in imap_codec, unsolicited HIGHESTMODSEQ response, and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15408576

## Concepts
- IMAP protocol
- email envelopes
- imap_codec
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
