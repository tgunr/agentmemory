---
type: CommandRun
title: Himalaya envelope list failed
description: Attempting to list emails for a specific date
resource: agentmemory://observation/obs_mtq6k3aj_242ad6b65f8a
tags: ["CLI query parsing", "himalaya email client", "command line syntax error", "commandrun"]
timestamp: 2026-09-06T19:03:53.510955+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_140024
importance: 2
confidence: 1
---
# Summary

An attempt to list email envelopes for '2026-09-06' using the himalaya CLI failed because the search query syntax was invalid. The parser could not reconcile the 'desc' sorter with the preceding arguments.

## Facts
- Command used: himalaya envelope list --account default 'date 2026-09-06' order by date desc --page-size 50
- Error: query parsing failed due to missing space between sorters
- The CLI expected a space between 'date' and the next filter/sorter

## Concepts
- CLI query parsing
- himalaya email client
- command line syntax error

_Importance: 2 · Confidence: 1_
