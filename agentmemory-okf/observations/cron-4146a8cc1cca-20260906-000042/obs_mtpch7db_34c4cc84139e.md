---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via Himalaya CLI
resource: agentmemory://observation/obs_mtpch7db_34c4cc84139e
tags: ["IMAP", "email envelopes", "himalaya cli", "untagged response", "commandrun"]
timestamp: 2026-09-06T05:01:50.347365+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_000042
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account created after 2026-09-05. No envelopes were found matching the criteria, though the underlying IMAP client reported several warnings during the connection/selection process.

## Facts
- Command used: himalaya -o json envelope list --account default after 2026-09-05
- Result returned an empty list []
- Logs indicate IMAP warnings regarding missing text and untagged responses
- HIGHESTMODSEQ is 15404988

## Concepts
- IMAP
- email envelopes
- himalaya cli
- untagged response

_Importance: 2 · Confidence: 1_
