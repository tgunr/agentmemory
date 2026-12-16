---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtssrbpz_09830fecf5f6
tags: ["IMAP protocol", "CLI email client", "imap_codec", "commandrun"]
timestamp: 2026-09-08T15:00:54.931477+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_100030
importance: 2
confidence: 1
---
# Summary

The user listed recent email envelopes using the himalaya CLI. The output includes several IMAP protocol warnings but successfully displays a table of recent messages.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-08
- IMAP client warnings detected regarding missing text and unsolicited HIGHESTMODSEQ responses
- Retrieved 4 recent emails with IDs 112116, 112115, 112114, and 112112

## Concepts
- IMAP protocol
- CLI email client
- imap_codec

_Importance: 2 · Confidence: 1_
