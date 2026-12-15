---
type: CommandRun
title: List Himalaya envelopes
description: Querying envelope list for default account via terminal
resource: agentmemory://observation/obs_mtv14xrw_65bdf17fc9a7
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T04:30:59.320606+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_233009
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the Himalaya CLI. The command returned several IMAP protocol warnings but successfully executed the list command, yielding an empty table structure.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-10
- Output shows IMAP warnings regarding missing text and untagged status responses
- HIGHESTMODSEQ is 15421002
- The envelope table header was returned but no rows were populated in the tail output

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
