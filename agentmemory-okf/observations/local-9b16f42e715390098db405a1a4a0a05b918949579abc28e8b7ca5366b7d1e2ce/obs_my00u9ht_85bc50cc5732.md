---
type: CommandRun
title: himalaya email search query parse error
description: himalaya envelope search rejected `not flag seen` query syntax
resource: agentmemory://observation/obs_my00u9ht_85bc50cc5732
tags: ["himalaya CLI", "email search query", "command-line email client", "query parsing", "commandrun"]
timestamp: 2026-12-23T11:00:21.521868+00:00
source: agentmemory
session_id: local-9b16f42e715390098db405a1a4a0a05b918949579abc28e8b7ca5366b7d1e2ce
importance: 5
confidence: 1
---
# Summary

A terminal command ran himalaya envelope search to query emails with `not flag seen`, but himalaya's query parser rejected the syntax. The error indicates the query grammar requires specific filter operators or nested filters rather than free-form `not flag seen`. The command exited with code 0 despite the parse error being printed to output.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope search --account default --query 'not flag seen' --page-size 30
- himalaya returned parse error: expected `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- Command exit code was 0 with wrapper status ok, though tool output contained an Error message
- Command duration was 1241 ms

## Concepts
- himalaya CLI
- email search query
- command-line email client
- query parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
