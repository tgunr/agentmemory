---
type: CommandRun
title: Himalaya envelope list command failed
description: Attempting to list emails for a specific date
resource: agentmemory://observation/obs_mtvno0q6_956c937ea749
tags: ["CLI syntax error", "himalaya cli", "email search query", "commandrun"]
timestamp: 2026-09-10T15:01:41.159634+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_100052
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The command failed because the CLI parser misidentified the flag --page-size as part of the search query string instead of a command-line argument.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10 --page-size 100
- Error: Syntax error in search email query
- The parser expected 'and', 'or', or end of input after the date, but encountered --page-size

## Concepts
- CLI syntax error
- himalaya cli
- email search query

_Importance: 3 · Confidence: 1_
