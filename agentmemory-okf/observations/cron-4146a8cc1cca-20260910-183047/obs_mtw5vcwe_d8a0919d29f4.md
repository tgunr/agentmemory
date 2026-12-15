---
type: discovery
title: himalaya CLI envelope list documentation
description: Inspecting help output for himalaya envelope list command
resource: agentmemory://observation/obs_mtw5vcwe_d8a0919d29f4
tags: ["CLI filtering", "query language", "himalaya envelope list", "email envelope management", "discovery"]
timestamp: 2026-09-10T23:31:16.615828+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_183047
importance: 3
confidence: 1
---
# Summary

The user inspected the help documentation for the 'himalaya envelope list' command to understand its filtering and sorting capabilities. This provides the syntax for querying specific email envelopes by date, sender, recipient, subject, or body.

## Facts
- Command: himalaya envelope list [OPTIONS] [QUERY]...
- Filter operators: not, and, or
- Filter conditions: date, before, after, from, to, subject, body, flag
- Sort syntax: starts with "order by" followed by kind (date, from, to, subject) and order (asc, desc)
- Option -f/--folder allows specifying the target folder

## Concepts
- CLI filtering
- query language
- himalaya envelope list
- email envelope management

## Files
- `himalaya`

_Importance: 3 · Confidence: 1_
