---
type: CommandRun
title: List IMAP envelopes
description: Querying email envelopes using himalaya CLI
resource: agentmemory://observation/obs_mtqnmfbs_942db0a3f252
tags: ["IMAP protocol", "envelope list", "imap_client", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-07T03:01:35.892759+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_220033
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for 2026-09-07 using the himalaya CLI. The operation returned an empty table, though the underlying imap_client produced several warnings regarding protocol responses.

## Facts
- Command executed: himalaya envelope list --account default -s 50 date 2026-09-07 order by date desc
- The command returned an empty list for the specified date
- Logs indicate imap_codec and imap_client warnings regarding missing text and untagged responses
- HIGHESTMODSEQ is 15408576

## Concepts
- IMAP protocol
- envelope list
- imap_client
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
