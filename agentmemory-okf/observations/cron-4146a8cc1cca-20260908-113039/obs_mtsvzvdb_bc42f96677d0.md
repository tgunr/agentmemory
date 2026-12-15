---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes for the default account
resource: agentmemory://observation/obs_mtsvzvdb_bc42f96677d0
tags: ["IMAP protocol", "email envelope", "himalaya cli", "imap_codec", "commandrun"]
timestamp: 2026-09-08T16:31:32.490282+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_113039
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the Himalaya CLI. Despite some IMAP protocol warnings regarding missing untagged responses, the command executed but returned no email entries for the specified date.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-08
- IMAP client warnings present: missing 'text' in codec and missing 'UNSEEN OK' untagged response
- HIGHESTMODSEQ is 15414432
- The command returned empty tables for both the initial attempt and the retry

## Concepts
- IMAP protocol
- email envelope
- himalaya cli
- imap_codec

_Importance: 2 · Confidence: 1_
