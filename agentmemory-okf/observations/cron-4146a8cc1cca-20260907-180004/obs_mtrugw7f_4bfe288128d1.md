---
type: CommandRun
title: Himalaya email search failure
description: Attempted to retrieve email thread via CLI
resource: agentmemory://observation/obs_mtrugw7f_4bfe288128d1
tags: ["CLI error handling", "email search syntax", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T23:01:01.316652+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 2
confidence: 1
---
# Summary

The user attempted to fetch an email thread using a numerical ID as a direct query argument. The himalaya CLI rejected this as it does not recognize raw numbers as valid search filters without a preceding keyword.

## Facts
- Command executed: himalaya envelope thread --account default 112108
- The query '112108' is invalid according to the himalaya parser
- Parser expects specific keywords like not, date, before, after, from, to, subject, body, or flag

## Concepts
- CLI error handling
- email search syntax
- himalaya CLI

_Importance: 2 · Confidence: 1_
