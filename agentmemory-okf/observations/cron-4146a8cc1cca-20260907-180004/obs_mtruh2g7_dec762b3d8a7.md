---
type: CommandRun
title: Failed Himalaya email search
description: Attempted to list email threads for account 112101
resource: agentmemory://observation/obs_mtruh2g7_dec762b3d8a7
tags: ["CLI error parsing", "email search syntax", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T23:01:09.409819+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 3
confidence: 1
---
# Summary

The attempt to retrieve email threads for account 112101 failed because the command interpreted the account ID as a malformed search query. The himalaya CLI requires explicit search operators rather than a bare numeric ID for thread filtering.

## Facts
- Command executed: himalaya envelope thread --account default 112101
- Error: query `112101` is unparseable
- Himalaya expects specific search operators: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI error parsing
- email search syntax
- himalaya CLI

_Importance: 3 · Confidence: 1_
