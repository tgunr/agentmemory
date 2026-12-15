---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtygdnxr_62f29b30e42f
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-12T14:00:59.241597+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_090022
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the himalaya CLI for the default account since 2026-09-12. While the command ran successfully, the output showed several IMAP protocol warnings and an empty list of envelopes.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-12
- IMAP warnings detected: missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15433022
- The command returned an empty table structure for the specified date

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- imap_codec

_Importance: 2 · Confidence: 1_
