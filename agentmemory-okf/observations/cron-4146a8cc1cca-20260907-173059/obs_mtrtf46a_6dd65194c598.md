---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list emails using a date filter via CLI
resource: agentmemory://observation/obs_mtrtf46a_6dd65194c598
tags: ["CLI syntax error", "email envelope search", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T22:31:38.713650+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_173059
importance: 3
confidence: 1
---
# Summary

An attempt to list email envelopes using a specific timestamp filter failed because the Himalaya CLI parser misidentified the --limit flag as part of the search query. This indicates a syntax error in how the query string is constructed or passed to the tool.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-07T19:00:57Z --limit 50
- Error: parser failed at the --limit flag within the search query
- The CLI tool expects a specific query syntax and cannot parse the limit flag appended to the date parameter

## Concepts
- CLI syntax error
- email envelope search
- himalaya CLI

_Importance: 3 · Confidence: 1_
