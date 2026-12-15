---
type: CommandRun
title: List Himalaya Envelopes
description: Running imap envelope list command via terminal
resource: agentmemory://observation/obs_mtxx2k8m_7fc1e0dcc93b
tags: ["IMAP protocol", "himalaya mail client", "imap_codec", "imap_client", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-12T05:00:28.529414+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_000001
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the default account on the specified date. The output shows some IMAP protocol warnings regarding missing text and untagged responses, followed by the start of a formatted table.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-12
- The command returned several imap_codec and imap_client warnings
- The output contains a header for an envelope table: ID, FLAGS, SUBJECT, FROM, DATE
- The HIGHESTMODSEQ is 15432163

## Concepts
- IMAP protocol
- himalaya mail client
- imap_codec
- imap_client
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
