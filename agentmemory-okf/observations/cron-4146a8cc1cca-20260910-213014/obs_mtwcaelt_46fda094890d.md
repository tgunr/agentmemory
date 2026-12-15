---
type: CommandRun
title: List Himalaya envelopes
description: Querying mail envelopes via Himalaya CLI
resource: agentmemory://observation/obs_mtwcaelt_46fda094890d
tags: ["IMAP protocol", "CLI mail client", "himalaya", "commandrun"]
timestamp: 2026-09-11T02:30:56.362922+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_213014
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account for the period after 2026-09-10. The command returned headers but no data, suggesting no recent emails exist in the specified timeframe.

## Facts
- Command executed: himalaya envelope list --account default "after 2026-09-10 order by date desc"
- Output contains IMAP protocol warnings regarding missing text and untagged responses
- The command returned an empty table structure (headers only), indicating no emails matched the criteria after 2026-09-10

## Concepts
- IMAP protocol
- CLI mail client
- himalaya

_Importance: 2 · Confidence: 1_
