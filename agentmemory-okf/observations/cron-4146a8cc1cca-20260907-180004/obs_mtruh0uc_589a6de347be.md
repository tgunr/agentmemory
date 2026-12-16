---
type: CommandRun
title: Himalaya email search error
description: Attempted to fetch email thread using account ID as query
resource: agentmemory://observation/obs_mtruh0uc_589a6de347be
tags: ["CLI error handling", "email search syntax", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T23:01:07.328172+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 2
confidence: 1
---
# Summary

An attempt was made to retrieve an email thread using a numeric identifier as a direct query. The himalaya CLI rejected this because it expects specific filter keywords rather than a raw number.

## Facts
- Command executed: himalaya envelope thread --account default 112102
- The tool failed because '112102' is not a valid search query syntax
- Expected query keywords: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI error handling
- email search syntax
- himalaya CLI

_Importance: 2 · Confidence: 1_
