---
type: CommandRun
title: Failed Himalaya email search command
description: Attempted to list envelopes using --after flag
resource: agentmemory://observation/obs_mtrhlkbh_281da9d0333c
tags: ["CLI query syntax", "email filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T17:00:44.182524+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 3
confidence: 1
---
# Summary

The attempt to filter emails by date using the --after flag failed because the tool expects the keyword 'after' directly in the query string rather than as a CLI flag. This indicates a syntax requirement for the himalaya CLI query parser.

## Facts
- Command used: himalaya envelope list --account default --after "2026-09-07"
- Error: The parser does not recognize "--after" as a valid query parameter
- Valid query keywords identified: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI query syntax
- email filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
