---
type: CommandRun
title: Failed Himalaya email search
description: Attempted to list emails after a specific date using CLI
resource: agentmemory://observation/obs_mtuskgnm_a7dc57785446
tags: ["CLI syntax error", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-10T00:31:07.082230+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_193030
importance: 3
confidence: 1
---
# Summary

The attempt to list emails using the himalaya CLI failed because the search query syntax was malformed. The command parser incorrectly included the output format flag within the search expression, preventing the retrieval of inbox messages.

## Facts
- Command: himalaya envelope list --account default -f INBOX "after 2026-09-09" -o json
- Error: Syntax error in search query; the parser expected 'and', 'or', or end of input after the date
- The CLI misinterpreted the '-o json' flag as part of the search query string

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
