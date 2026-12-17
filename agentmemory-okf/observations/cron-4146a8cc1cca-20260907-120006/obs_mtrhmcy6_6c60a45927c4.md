---
type: CommandRun
title: Failed email search via himalaya CLI
description: Attempted to fetch email thread using account ID as search query
resource: agentmemory://observation/obs_mtrhmcy6_6c60a45927c4
tags: ["CLI query syntax", "email filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T17:01:21.287972+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 2
confidence: 1
---
# Summary

The user attempted to retrieve an email thread using a numeric identifier, but the himalaya CLI interpreted the number as a malformed search query. The command failed because the query lacks required filter syntax.

## Facts
- Command: himalaya envelope thread --account default 112106
- Error: '112106' is not a valid search query parameter
- The CLI expects specific filter keywords like 'from', 'to', 'subject', or 'date'

## Concepts
- CLI query syntax
- email filtering
- himalaya CLI

_Importance: 2 · Confidence: 1_
