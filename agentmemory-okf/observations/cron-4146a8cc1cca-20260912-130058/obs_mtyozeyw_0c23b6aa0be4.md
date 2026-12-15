---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via CLI
resource: agentmemory://observation/obs_mtyozeyw_0c23b6aa0be4
tags: ["CLI email client", "himalaya", "commandrun"]
timestamp: 2026-09-12T18:01:50.979203+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_130058
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes received after 2026-09-12 using the himalaya CLI. The command executed successfully but returned no data rows, only the table header.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-12
- Output contains headers for ID, FLAGS, SUBJECT, FROM, and DATE
- The list returned is currently empty based on the provided output

## Concepts
- CLI email client
- himalaya

_Importance: 2 · Confidence: 1_
