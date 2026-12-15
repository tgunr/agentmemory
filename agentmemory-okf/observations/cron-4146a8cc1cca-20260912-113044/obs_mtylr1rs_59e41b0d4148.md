---
type: CommandRun
title: List Himalaya email envelopes
description: Querying default account for envelopes after 2026-09-12
resource: agentmemory://observation/obs_mtylr1rs_59e41b0d4148
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-12T16:31:21.777469+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_113044
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the Himalaya CLI for the default account. No envelopes were found matching the criteria, although several IMAP protocol warnings were logged during the process.

## Facts
- Command: himalaya envelope list --account default -o json after 2026-09-12
- The command returned an empty list: []
- IMAP warnings observed regarding missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15433657

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
