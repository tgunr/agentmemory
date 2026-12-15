---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtxmdsvh_73059568aad5
tags: ["IMAP protocol", "email envelopes", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-12T00:01:17.158782+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_190013
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account created after 2026-09-11. The command returned IMAP protocol warnings but no actual envelope entries in the resulting table.

## Facts
- Command executed: himalaya envelope list --account default 'after 2026-09-11'
- Output contains IMAP codec warnings regarding missing text and unsolicited status responses
- HIGHESTMODSEQ is 15432066
- The table header is present but contains no data rows

## Concepts
- IMAP protocol
- email envelopes
- himalaya CLI
- imap_codec

_Importance: 3 · Confidence: 1_
