---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtsvzn0t_ff572f15e5d6
tags: ["IMAP protocol", "CLI mail client", "himalaya", "envelope list", "commandrun"]
timestamp: 2026-09-08T16:31:21.660530+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_113039
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for the current date. The output shows IMAP protocol warnings but no email entries were returned in the table.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-08
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ status
- The command returned an empty table structure for the specified date

## Concepts
- IMAP protocol
- CLI mail client
- himalaya
- envelope list

## Files
- `N/A`

_Importance: 2 · Confidence: 1_
