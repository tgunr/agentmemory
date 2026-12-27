---
type: CommandRun
title: Himalaya email search failed due invalid query syntax
description: Cron task attempted to retrieve recent emails with himalaya envelope search
resource: agentmemory://observation/obs_mxxitjd0_a58e0985c28e
tags: ["Himalaya CLI envelope search", "email search query parsing", "cron automation failure", "commandrun"]
timestamp: 2026-12-21T17:00:22.212058+00:00
source: agentmemory
session_id: local-9c6fb80ca93ae9d36592e72aa02dbe52dca01b0a0984e5f20fb72201574c18b6
importance: 4
confidence: 1
---
# Summary

A cron task tried to list recent emails using the himalaya CLI, but the search query syntax was invalid because the conjunction before order by date desc was incomplete. The command produced no email results and failed with exit status 1.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account default --page-size 60 "after 2026-12-18 and order by date desc" 2>&1
- The command targeted the default account, requested 60 emails after 2026-12-18 ordered by date descending, but exited with code 1.
- Himalaya rejected the query with: cannot parse search emails query `after 2026-12-18 and`, found end of input expected space after `and`.
- Task ID: cron:4146a8cc1cca:47ae7d6da02f4e04bbdc27afde41d2db

## Concepts
- Himalaya CLI envelope search
- email search query parsing
- cron automation failure

_Importance: 4 · Confidence: 1_
