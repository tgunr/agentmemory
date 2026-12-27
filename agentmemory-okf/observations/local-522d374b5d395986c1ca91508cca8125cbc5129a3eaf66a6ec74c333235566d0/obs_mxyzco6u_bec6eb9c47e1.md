---
type: CommandRun
title: himalaya email search fails due to query syntax error
description: Searching emails with --subject flag on default and gmail accounts
resource: agentmemory://observation/obs_mxyzco6u_bec6eb9c47e1
tags: ["himalaya CLI", "email search query syntax", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-22T17:30:54.966713+00:00
source: agentmemory
session_id: local-522d374b5d395986c1ca91508cca8125cbc5129a3eaf66a6ec74c333235566d0
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search emails across two himalaya accounts using --subject and --page-size flags, but every query failed because himalaya's query language does not accept the -- prefix for field names. The command completed with exit code 0 despite the parse errors, meaning the failure was silent at the shell level.

## Facts
- Command searched emails for subjects "deadline" and "due" using /opt/homebrew/bin/himalaya envelope search on accounts "default" and "gmail"
- All four queries failed with "cannot parse search emails query" error
- Himalaya query parser rejects --subject syntax, expects bare keywords like subject, date, from, to, body, flag, or nested filters
- Exit code was 0 despite all queries producing errors; duration 2530ms
- Task ID: cron:4146a8cc1cca:1828b38e02244bdf84b95446e4fb8262

## Concepts
- himalaya CLI
- email search query syntax
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
