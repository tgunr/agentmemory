---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list emails via CLI for a specific date
resource: agentmemory://observation/obs_mtye834l_867344c03dfb
tags: ["CLI syntax error", "query parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T13:00:39.753425+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_080015
importance: 3
confidence: 1
---
# Summary

The user attempted to list envelopes for a specific date using the himalaya CLI tool. The command failed because the search query string was incorrectly formatted, causing the parser to treat flags as part of the query itself.

## Facts
- Command: himalaya envelope list --account default date 2026-09-12 -o json
- Error: The query parser failed because it encountered '-o json' where it expected a logical operator (and/or) or end of input
- The issue is a syntax error in the command line argument parsing for the search query

## Concepts
- CLI syntax error
- query parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
