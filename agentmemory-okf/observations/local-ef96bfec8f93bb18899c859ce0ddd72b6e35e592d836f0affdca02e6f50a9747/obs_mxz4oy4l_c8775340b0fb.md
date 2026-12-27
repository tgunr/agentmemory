---
type: CommandRun
title: himalaya envelope search --help lookup
description: Inspected search query DSL and options for himalaya email client
resource: agentmemory://observation/obs_mxz4oy4l_c8775340b0fb
tags: ["himalaya CLI", "email search query DSL", "commandrun"]
timestamp: 2026-12-22T20:00:25.797488+00:00
source: agentmemory
session_id: local-ef96bfec8f93bb18899c859ce0ddd72b6e35e592d836f0affdca02e6f50a9747
importance: 2
confidence: 1
---
# Summary

Ran himalaya envelope search help to understand the email search DSL and available options. The command succeeded and documented the full query syntax including filters, boolean operators, sorting, and pagination/mailbox options.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Exit code 0, no error
- Search query supports conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Conditions combinable with and, or, not; groupable with parentheses
- Sorting via "order by date|from|to|subject [asc|desc]"
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25 fallback), -w/--max-width, -r/--recipient

## Concepts
- himalaya CLI
- email search query DSL

_Importance: 2 · Confidence: 1_
