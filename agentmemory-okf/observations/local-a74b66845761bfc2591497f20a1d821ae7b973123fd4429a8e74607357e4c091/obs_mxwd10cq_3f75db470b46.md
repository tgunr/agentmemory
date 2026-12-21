---
type: CommandRun
title: himalaya email search failed due to query flag placement
description: Terminal command searched unread emails via himalaya CLI for default and gmail accounts
resource: agentmemory://observation/obs_mxwd10cq_3f75db470b46
tags: ["CLI flag parsing", "email search query", "himalaya", "メール検索", "commandrun"]
timestamp: 2026-12-20T21:30:26.954959+00:00
source: agentmemory
session_id: local-a74b66845761bfc2591497f20a1d821ae7b973123fd4429a8e74607357e4c091
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search unread emails using the himalaya CLI for two accounts, but --page-size 20 was included inside the quoted search query instead of as a separate argument. Himailaya interpreted the flag as part of the query syntax and rejected it, producing parse errors for both accounts. The shell pipeline still exited 0 because tail succeeded after himalaya wrote errors to stderr.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope search --account default "not flag seen" --page-size 20 and same for --account gmail
- Error: cannot parse search emails query `not flag seen --page-size 20` — found '-' expected space between filters, `and`, `or`, or end of input
- Both account searches (default and gmail) failed with identical parse error
- --page-size 20 was passed inside the quoted query string rather than as a separate CLI flag
- Exit code was 0 despite himalaya errors; error_message null, is_error false
- Duration: 2369 ms; task_id: cron:4146a8cc1cca:9087f7f368184902b37cf4d325696bfc

## Concepts
- CLI flag parsing
- email search query
- himalaya
- メール検索

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
