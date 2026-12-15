---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying mail account for envelopes since 2026-09-12
resource: agentmemory://observation/obs_mtyuawbm_147ae42f3efb
tags: ["IMAP protocol", "Himalaya CLI", "mail envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-12T20:30:44.763225+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_153015
importance: 2
confidence: 1
---
# Summary

The user attempted to list mail envelopes using the Himalaya CLI for the default account. The command executed successfully but returned no messages for the specified date, accompanied by IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-12
- The command returned an empty table header with no email entries
- IMAP client reported several warnings regarding imap_codec and missing UNSEEN responses
- HIGHESTMODSEQ is 15435093

## Concepts
- IMAP protocol
- Himalaya CLI
- mail envelope
- imap_codec

_Importance: 2 · Confidence: 1_
