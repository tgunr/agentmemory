---
type: CommandRun
title: Himalaya CLI email list failed
description: Attempted to list recent emails from INBOX for a specific date
resource: agentmemory://observation/obs_mtq25ysr_6a49d6b07a0c
tags: ["CLI syntax error", "Email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-06T17:00:56.039050+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_120011
importance: 3
confidence: 1
---
# Summary

The user attempted to fetch a list of emails from the INBOX for 2026-09-06 using the Himalaya CLI. The command failed because the search query syntax was invalid, specifically regarding how multiple filters are concatenated.

## Facts
- Command: himalaya envelope list --account default date 2026-09-06 -s 50 -f INBOX
- Error: Syntax error in search query; expected 'and', 'or', or end of input after the date
- The CLI failed to parse the combination of date, limit (-s), and folder (-f) flags within the query string

## Concepts
- CLI syntax error
- Email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
