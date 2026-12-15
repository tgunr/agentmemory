---
type: CommandRun
title: Explore himalaya envelope list command
description: Checking help documentation for envelope querying and sorting
resource: agentmemory://observation/obs_mtxfy5sk_7c0985af41ec
tags: ["CLI query language", "envelope filtering", "himalaya", "command line interface", "commandrun"]
timestamp: 2026-09-11T21:01:09.712368+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_160044
importance: 3
confidence: 1
---
# Summary

The user ran the help command for 'himalaya envelope list' to understand how to filter and sort email envelopes. This reveals a powerful query language combining logical operators with specific metadata filters (sender, recipient, subject, etc.) and multi-level sorting.

## Facts
- Command: himalaya envelope list [OPTIONS] [QUERY]...
- Filter operators: not, and, or
- Filter conditions: date, before, after, from, to, subject, body, flag
- Sort query syntax: starts with "order by" followed by kind and order (asc/desc)
- Sort kinds: date, from, to, subject
- Option -f/--folder allows specifying a target folder

## Concepts
- CLI query language
- envelope filtering
- himalaya
- command line interface

_Importance: 3 · Confidence: 1_
