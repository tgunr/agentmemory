---
type: CommandRun
title: himalaya email search query failed due to syntax error
description: Terminal command attempted to search unseen emails with himalaya CLI
resource: agentmemory://observation/obs_mxxo6jgd_a19591dfe68e
tags: ["himalaya email CLI", "email search query parsing", "command-line argument syntax", "commandrun"]
timestamp: 2026-12-21T19:30:26.941561+00:00
source: agentmemory
session_id: local-30b78680494afdfdbd58c54a9366622ccef3f5d3b437d0413740a125d35afc2f
importance: 3
confidence: 1
---
# Summary

A himalaya CLI email search was run to find unseen messages, but the --page-size flag was placed inside the quoted query string. Himalaya's query parser rejected the input because it expects field-based syntax (e.g., subject:) rather than raw text plus flags. The command completed with exit code 0 but produced an error message instead of email results.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "not seen" --page-size 40
- Error: cannot parse search emails query `not seen --page-size 40`; himalaya expected `subject` after field position
- Exit code: 0, duration: 842ms, no crash but search returned no results
- Task ID: cron:4146a8cc1cca:67a90f4498c143639b22818c5a3f339c

## Concepts
- himalaya email CLI
- email search query parsing
- command-line argument syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
