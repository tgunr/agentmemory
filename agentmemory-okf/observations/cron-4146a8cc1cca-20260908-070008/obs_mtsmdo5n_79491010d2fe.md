---
type: CommandRun
title: Himalaya CLI command failed
description: Attempting to list emails via terminal
resource: agentmemory://observation/obs_mtsmdo5n_79491010d2fe
tags: ["CLI syntax error", "himalaya cli", "email query parsing", "commandrun"]
timestamp: 2026-09-08T12:02:20.163463+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_070008
importance: 2
confidence: 1
---
# Summary

An attempt was made to list inbox emails from 2026-09-08 using the himalaya CLI. The command failed because the query syntax for sorting and subject filtering was malformed.

## Facts
- Command: himalaya envelope list --account default --folder inbox date 2026-09-08 order by date desc subject -s 50 -o json
- Error: Query parsing failed due to syntax error near 'subject'
- Expected space after 'subject', 'asc', 'desc', or other sorters

## Concepts
- CLI syntax error
- himalaya cli
- email query parsing

_Importance: 2 · Confidence: 1_
