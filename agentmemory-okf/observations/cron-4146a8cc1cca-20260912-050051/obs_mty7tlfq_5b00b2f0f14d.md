---
type: CommandRun
title: List Himalaya envelopes
description: Querying the Himalaya CLI for recent messages
resource: agentmemory://observation/obs_mty7tlfq_5b00b2f0f14d
tags: ["himalaya cli", "email envelope management", "commandrun"]
timestamp: 2026-09-12T10:01:25.955491+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_050051
importance: 2
confidence: 1
---
# Summary

The user attempted to list all envelopes in the default Himalaya account created after 2026-09-12. The command returned an empty list, indicating no recent messages exist in this account.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-12
- Output contains an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE
- No envelopes were found matching the criteria after the specified timestamp

## Concepts
- himalaya cli
- email envelope management

_Importance: 2 · Confidence: 1_
