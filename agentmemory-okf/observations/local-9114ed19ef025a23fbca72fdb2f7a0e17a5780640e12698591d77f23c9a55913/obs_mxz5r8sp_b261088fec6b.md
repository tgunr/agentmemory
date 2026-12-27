---
type: CommandRun
title: List Gmail inbox envelopes via himalaya
description: Cron task fetched recent 25 emails from gmail account
resource: agentmemory://observation/obs_mxz5r8sp_b261088fec6b
tags: ["email triage", "himalaya CLI", "commandrun"]
timestamp: 2026-12-22T20:30:12.553172+00:00
source: agentmemory
session_id: local-9114ed19ef025a23fbca72fdb2f7a0e17a5780640e12698591d77f23c9a55913
importance: 3
confidence: 1
---
# Summary

Ran himalaya to list recent Gmail envelopes for a cron task. Returned roughly 25 messages including promo emails, a Plex security alert, and a thread of "Re: Hermes Agent" replies from davec@mac.com. Output was truncated mid-table.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25
- Duration: 2446ms, status ok, no error
- Top recent emails include MyMiniFactory deal (ID 114917), multiple "Re: Hermes Agent" from davec@mac.com (IDs 114916-114898), Termly privacy laws (114913), Plex new sign-in (114901)
- Output truncated after ~25 rows; envelope IDs descending from 114917

## Concepts
- email triage
- himalaya CLI

_Importance: 3 · Confidence: 1_
