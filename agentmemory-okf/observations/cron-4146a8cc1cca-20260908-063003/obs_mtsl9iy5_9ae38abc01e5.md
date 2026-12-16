---
type: CommandRun
title: List Himalaya envelopes
description: Querying encrypted envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtsl9iy5_9ae38abc01e5
tags: ["himalaya CLI", "envelope encryption", "encrypted messaging", "commandrun"]
timestamp: 2026-09-08T11:31:07.171705+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_063003
importance: 2
confidence: 1
---
# Summary

The user attempted to list encrypted envelopes using the himalaya CLI for the current date. The command returned an empty table, indicating no recent envelopes exist in the default account.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-08
- Output returned table headers only: ID, FLAGS, SUBJECT, FROM, DATE
- No envelopes were found matching the date criteria

## Concepts
- himalaya CLI
- envelope encryption
- encrypted messaging

_Importance: 2 · Confidence: 1_
