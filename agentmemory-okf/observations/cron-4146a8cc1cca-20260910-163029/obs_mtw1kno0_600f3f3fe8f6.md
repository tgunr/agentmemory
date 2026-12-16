---
type: discovery
title: himalaya envelope list CLI documentation
description: Exploration of envelope listing and filtering capabilities
resource: agentmemory://observation/obs_mtw1kno0_600f3f3fe8f6
tags: ["CLI query language", "envelope filtering", "himalaya CLI", "email management", "discovery"]
timestamp: 2026-09-10T21:30:58.891349+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_163029
importance: 3
confidence: 1
---
# Summary

The user inspected the help documentation for the 'himalaya envelope list' command to understand how to filter and sort email envelopes. This reveals the advanced query language available for searching by date, sender, recipient, subject, body, and flags.

## Facts
- Command: himalaya envelope list [OPTIONS] [QUERY]...
- Filter operators: not, and, or
- Filter conditions: date, before, after, from, to, subject, body, flag
- Sort syntax: starts with "order by" followed by [kind] [order]
- Sort kinds: date, from, to, subject
- Sort orders: asc, desc
- Option -f/--folder allows specifying a specific folder

## Concepts
- CLI query language
- envelope filtering
- himalaya CLI
- email management

## Files
- `N/A`

_Importance: 3 · Confidence: 1_
