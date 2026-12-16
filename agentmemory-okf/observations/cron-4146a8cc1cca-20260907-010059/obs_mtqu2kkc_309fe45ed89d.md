---
type: CommandRun
title: Failed Himalaya email search query
description: Attempted to list inbox emails with specific date sorting
resource: agentmemory://observation/obs_mtqu2kkc_309fe45ed89d
tags: ["CLI syntax error", "Email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T06:02:06.871621+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_010059
importance: 2
confidence: 1
---
# Summary

An attempt to list the most recent emails from the INBOX using the Himalaya CLI failed due to a syntax error in the search query string. The parser identified a missing space between the sorting instruction and the date filter.

## Facts
- Command used: himalaya envelope list --account default --folder INBOX -s 20 -o json 'order by date desc' 'date 2026-09-07'
- Error: parsing failure in the search query
- Parser expected a space after keywords like date, asc, desc, from, or to

## Concepts
- CLI syntax error
- Email search query
- himalaya CLI

_Importance: 2 · Confidence: 1_
