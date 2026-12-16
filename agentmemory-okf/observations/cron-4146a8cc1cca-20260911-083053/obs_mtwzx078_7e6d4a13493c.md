---
type: CommandRun
title: Explore himalaya envelope list CLI
description: Checking help documentation for envelope filtering and sorting
resource: agentmemory://observation/obs_mtwzx078_7e6d4a13493c
tags: ["CLI query language", "envelope filtering", "himalaya CLI", "command line sorting", "commandrun"]
timestamp: 2026-09-11T13:32:21.951206+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_083053
importance: 3
confidence: 1
---
# Summary

The user investigated the CLI syntax for the 'himalaya' tool to understand how to query, filter, and sort email envelopes. This provides the necessary syntax for programmatic or manual envelope retrieval.

## Facts
- Command: himalaya envelope list [OPTIONS] [QUERY]...
- Filter operators: not, and, or
- Filter conditions: date, before, after, from, to, subject, body, flag
- Sort syntax: "order by" followed by kind (date, from, to, subject) and order (asc, desc)
- Option -f, --folder allows specifying a target folder

## Concepts
- CLI query language
- envelope filtering
- himalaya CLI
- command line sorting

_Importance: 3 · Confidence: 1_
