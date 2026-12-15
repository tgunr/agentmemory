---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes for 2026-08-30 via himalaya CLI
resource: agentmemory://observation/obs_mtfei26g_760dd288daac
tags: ["IMAP protocol", "CLI envelope listing", "himalaya", "commandrun"]
timestamp: 2026-08-30T06:00:47.748162+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_010010
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. While the command executed successfully, the output shows IMAP protocol warnings and no actual email entries in the resulting table.

## Facts
- Command executed: himalaya envelope list --account default date 2026-08-30
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ responses
- Command returned an empty table header for the specified date

## Concepts
- IMAP protocol
- CLI envelope listing
- himalaya

## Files
- `none`

_Importance: 3 · Confidence: 1_
