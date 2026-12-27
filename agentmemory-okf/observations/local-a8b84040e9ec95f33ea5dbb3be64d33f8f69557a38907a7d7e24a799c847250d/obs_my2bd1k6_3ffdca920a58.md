---
type: CommandRun
title: Himalaya CLI commands fail due to invalid subcommand and query syntax
description: Terminal command run via cron task attempting to list mailboxes and search unread emails
resource: agentmemory://observation/obs_my2bd1k6_3ffdca920a58
tags: ["himalaya CLI", "CLI subcommand error", "email search query syntax", "cron task", "commandrun"]
timestamp: 2026-12-25T01:30:26.214576+00:00
source: agentmemory
session_id: local-a8b84040e9ec95f33ea5dbb3be64d33f8f69557a38907a7d7e24a799c847250d
importance: 4
confidence: 1
---
# Summary

A terminal command run under a cron task tried to use the himalaya email CLI to list folders and search unread emails. Both invocations failed: 'folder' is not a valid subcommand, and the search query 'not flag seen -s 15' has a syntax error because '-s 15' was not separated properly and the query parser expects 'and'/'or' between filters. Despite the errors, the shell reported exit code 0.

## Facts
- Command attempted: himalaya folder list --account default
- Error: unrecognized subcommand 'folder' for himalaya CLI
- Command attempted: himalaya envelope search --account default "not flag seen" -s 15
- Error: cannot parse search emails query, expected space between filters, 'and', 'or', or end of input
- Exit code reported as 0 despite command errors
- Tool: terminal, timeout 120s, duration 813ms
- Task ID: cron:4146a8cc1cca:420240694a4047909587d92fb1bca5c7

## Concepts
- himalaya CLI
- CLI subcommand error
- email search query syntax
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
