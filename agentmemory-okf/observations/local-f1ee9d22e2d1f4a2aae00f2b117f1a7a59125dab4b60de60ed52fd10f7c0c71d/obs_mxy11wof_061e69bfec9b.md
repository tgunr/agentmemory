---
type: CommandRun
title: himalaya envelope search help retrieved
description: Terminal command to view himalaya email CLI search help
resource: agentmemory://observation/obs_mxy11wof_061e69bfec9b
tags: ["email CLI", "query DSL", "himalaya envelope search", "commandrun"]
timestamp: 2026-12-22T01:30:45.807899+00:00
source: agentmemory
session_id: local-f1ee9d22e2d1f4a2aae00f2b117f1a7a59125dab4b60de60ed52fd10f7c0c71d
importance: 2
confidence: 1
---
# Summary

A terminal command retrieved the help text for himalaya envelope search, revealing the query DSL and CLI options for searching email envelopes. This was a read-only discovery operation to understand the email CLI's search capabilities.

## Facts
- Command executed: himalaya envelope search --help piped through head -40
- Exit code 0, status ok, no error
- Query DSL supports conditions: date, after yyyy-mm-dd, from, to, subject, body, flag seen|answered|flagged|draft
- Logical operators: and, or, not; grouping with parentheses
- Sort syntax: order by date|from|to|subject asc|desc
- Options: --mailbox, --page (default 1), --page-size (fallback 25), --max-width, --recipient

## Concepts
- email CLI
- query DSL
- himalaya envelope search

_Importance: 2 · Confidence: 1_
