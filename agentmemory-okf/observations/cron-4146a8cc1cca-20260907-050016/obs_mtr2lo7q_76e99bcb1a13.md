---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails for a specific date and folder
resource: agentmemory://observation/obs_mtr2lo7q_76e99bcb1a13
tags: ["CLI syntax error", "himalaya CLI", "query parsing", "commandrun"]
timestamp: 2026-09-07T10:00:54.994635+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_050016
importance: 3
confidence: 1
---
# Summary

An attempt to list emails using the Himalaya CLI failed due to a syntax error in the search query. The parser expects logical operators to connect query terms rather than direct flag placement in the query string.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-07 --folders INBOX
- The query parser failed at the space between the date and the folder flag
- Error message indicates an expected logical operator like 'and' or 'or' instead of the '--folders' flag

## Concepts
- CLI syntax error
- himalaya CLI
- query parsing

_Importance: 3 · Confidence: 1_
