---
type: CommandRun
title: Himalaya envelope list failed
description: Attempted to list emails using a timestamp-based search query
resource: agentmemory://observation/obs_mtw4suww_523b52446bb8
tags: ["CLI error", "query parsing", "himalaya CLI", "email search syntax", "commandrun"]
timestamp: 2026-09-10T23:01:20.379001+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_180043
importance: 3
confidence: 1
---
# Summary

An attempt was made to fetch recent emails using the Himalaya CLI with a temporal filter. The command failed because the search query syntax for the 'after' parameter was invalid according to the tool's parser.

## Facts
- Command: himalaya envelope list --account default after 2026-09-10T22:01:23Z
- Error: Query parsing failed due to missing backslash at the end of the timestamp
- The error message suggests the parser expects an escaped character or specific format for the timestamp

## Concepts
- CLI error
- query parsing
- himalaya CLI
- email search syntax

_Importance: 3 · Confidence: 1_
