---
type: CommandRun
title: Failed Himalaya email search query
description: Attempted to list emails from inbox after a specific date
resource: agentmemory://observation/obs_mtqzebc3_14aaffba8165
tags: ["CLI syntax error", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T08:31:12.863214+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_033020
importance: 3
confidence: 1
---
# Summary

An attempt to retrieve emails via the Himalaya CLI failed due to a syntax error in the query string. The shell interpreted the command-line arguments as part of the email search filter instead of separate CLI flags.

## Facts
- Command: himalaya envelope list --account default --folder INBOX "after 2026-09-06" --output json
- Error: The parser failed because the search query "after 2026-09-06 --output json" incorrectly included the CLI flag as part of the query string
- Expected query structure: search operators (and/or) or end of input

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
