---
type: CommandRun
title: himalaya envelope list help documentation
description: Investigating CLI syntax for envelope filtering and sorting
resource: agentmemory://observation/obs_mtrb78gg_a82b01b53d5f
tags: ["CLI query language", "envelope filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T14:01:37.931229+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_090042
importance: 3
confidence: 1
---
# Summary

The user executed the help command for 'himalaya envelope list' to understand how to query, filter, and sort email envelopes via the CLI. This information is essential for constructing complex search queries for the application.

## Facts
- Command: himalaya envelope list [OPTIONS] [QUERY]...
- Filter operators: not, and, or
- Filter conditions: date, before, after, from, to, subject, body, flag
- Sort syntax: starts with "order by" using kinds (date, from, to, subject) and orders (asc, desc)
- Options: --folder (default: INBOX), --page, --page-size, --account

## Concepts
- CLI query language
- envelope filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
