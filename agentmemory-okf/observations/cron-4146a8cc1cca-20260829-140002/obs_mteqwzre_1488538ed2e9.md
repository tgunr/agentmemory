---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mteqwzre_1488538ed2e9
tags: ["IMAP protocol", "CLI email client", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-08-29T19:00:33.670375+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_140002
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account using the himalaya CLI. The command returned IMAP protocol warnings but successfully produced a table header for the envelope list.

## Facts
- Command executed: himalaya envelope list --account default after 2026-08-29
- IMAP warnings present: imap_codec rectified missing text, received unsolicited HIGHESTMODSEQ 15374473, and missing UNSEEN OK untagged response
- Command exited with code 0

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- imap_codec

_Importance: 3 · Confidence: 1_
