---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list Gmail envelopes for a specific date
resource: agentmemory://observation/obs_mxnzwa1g_796a7ce50a89
tags: ["CLI argument error", "himalaya CLI", "envelope listing", "commandrun"]
timestamp: 2026-12-15T01:00:41.812802+00:00
source: agentmemory
session_id: local-2871946c0696b39f8d6e5c7391d3057f413020ae229089e3adf0eaf3ede51e82
importance: 3
confidence: 1
---
# Summary

An attempt was made to list Gmail envelopes using a date argument that the himalaya tool does not recognize. The command failed due to incorrect CLI argument usage, requiring a syntax check of the himalaya envelope list options.

## Facts
- Command used: himalaya envelope list --account gmail --page-size 50 "date 2026-12-14"
- Error: unexpected argument 'date 2026-12-14' found
- The command syntax for filtering by date is incorrect for the himalaya CLI

## Concepts
- CLI argument error
- himalaya CLI
- envelope listing

_Importance: 3 · Confidence: 1_
