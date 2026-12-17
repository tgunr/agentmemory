---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtxuz12k_3e733f9b3fee
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-12T04:01:44.487236+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_230052
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes since 2026-09-11 using the himalaya CLI. The operation returned no envelopes, and the logs indicated several IMAP protocol warnings/errors during the sync process.

## Facts
- Command used: himalaya envelope list --account default -o json after 2026-09-11
- The command returned an empty list []
- IMAP logs show warnings regarding missing text and unsolicited status (HIGHESTMODSEQ 15432163)
- Warnings indicate missing UNSEEN OK untagged response from the IMAP server

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
