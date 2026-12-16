---
type: CommandRun
title: Examine himalaya envelope list command
description: Discovering CLI help for envelope querying and sorting
resource: agentmemory://observation/obs_mtfba4x8_678afd8b848a
tags: ["CLI query language", "envelope filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-08-30T04:30:39.209208+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_233004
importance: 3
confidence: 1
---
# Summary

The user executed the help command for 'himalaya envelope list' to understand how to filter and sort email envelopes. This reveals a powerful query language for searching by date, sender, recipient, subject, and body.

## Facts
- Command syntax: himalaya envelope list [OPTIONS] [QUERY]...
- Filter operators: not, and, or
- Filter conditions: date, before, after, from, to, subject, body, flag
- Sort syntax: starts with "order by" followed by kinds (date, from, to, subject) and orders (asc, desc)
- Option -f or --folder allows specifying a folder

## Concepts
- CLI query language
- envelope filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
