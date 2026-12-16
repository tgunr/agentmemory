---
type: CommandRun
title: Failed email search with himalaya
description: Attempting to list inbox envelopes after a specific date
resource: agentmemory://observation/obs_mto4iegb_64d89ca5ac36
tags: ["CLI query syntax", "email filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T08:31:02.996111+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_033016
importance: 2
confidence: 1
---
# Summary

An attempt to list emails using the himalaya CLI failed due to an invalid query syntax. The tool expects specific keywords like 'after' or 'from' but cannot parse the 'inbox' segment as provided.

## Facts
- Command executed: himalaya envelope list --account default inbox after 2026-08-30
- The error indicates a syntax error in the query string
- The parser failed because it did not recognize the positional 'inbox' keyword in conjunction with the 'after' filter

## Concepts
- CLI query syntax
- email filtering
- himalaya CLI

_Importance: 2 · Confidence: 1_
