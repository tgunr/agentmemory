---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list recent emails via Himalaya CLI
resource: agentmemory://observation/obs_mtvmo6qn_22bcd5364da8
tags: ["CLI syntax error", "Email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-10T14:33:49.337044+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_093045
importance: 3
confidence: 1
---
# Summary

The attempt to filter emails by timestamp using the Himalaya CLI failed due to a syntax error in the query string. The parser requires a specific format for the `after` keyword that was not met by the provided quoted timestamp.

## Facts
- Command executed: himalaya envelope list --account default 'after "2026-09-10 14:01:57"'
- Error: cannot parse search emails query
- Syntax error: expected space after `after`, or pattern after `after`

## Concepts
- CLI syntax error
- Email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
