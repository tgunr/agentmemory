---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list emails using a timestamp filter
resource: agentmemory://observation/obs_mtwzwjia_261359f10cbf
tags: ["CLI parsing error", "Himalaya email client", "search query syntax", "commandrun"]
timestamp: 2026-09-11T13:32:00.316253+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_083053
importance: 3
confidence: 1
---
# Summary

An attempt was made to list email envelopes using the Himalaya CLI with a time-based filter. The search query parser failed, indicating the syntax for the 'after' filter is incorrect or requires specific escaping.

## Facts
- Command used: himalaya envelope list -o json --account default -- after 2026-09-11T13:01:34Z
- The command failed due to a parsing error in the search query
- Error message: "found end of input expected backslash"

## Concepts
- CLI parsing error
- Himalaya email client
- search query syntax

_Importance: 3 · Confidence: 1_
