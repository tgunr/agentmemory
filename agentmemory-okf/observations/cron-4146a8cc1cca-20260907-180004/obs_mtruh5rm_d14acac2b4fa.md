---
type: CommandRun
title: Failed email search with himalaya
description: Attempting to retrieve thread via himalaya CLI
resource: agentmemory://observation/obs_mtruh5rm_d14acac2b4fa
tags: ["CLI error handling", "email search syntax", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T23:01:13.711388+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 3
confidence: 1
---
# Summary

The attempt to fetch a specific email thread using the himalaya CLI failed because the ID `112098` was interpreted as a malformed search query rather than a direct identifier. The tool requires specific filter keywords to parse search queries correctly.

## Facts
- Command used: himalaya envelope thread --account default 112098
- Error: cannot parse search emails query `112098`
- Expected query filters: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI error handling
- email search syntax
- himalaya CLI

_Importance: 3 · Confidence: 1_
