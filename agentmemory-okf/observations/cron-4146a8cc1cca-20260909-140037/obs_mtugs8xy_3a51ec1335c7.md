---
type: CommandRun
title: Himalaya envelope list command failure
description: Attempting to list emails after a specific timestamp
resource: agentmemory://observation/obs_mtugs8xy_3a51ec1335c7
tags: ["CLI syntax error", "ISO 8601 parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-09T19:01:14.941715+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_140037
importance: 3
confidence: 1
---
# Summary

The attempt to list emails using the Himalaya CLI failed because the search query syntax for the 'after' parameter was invalid. The error indicates a parsing issue with the timestamp or the end of the input string.

## Facts
- Command: himalaya envelope list --account default -o json after 2026-09-09T18:31:11Z
- Error: syntax error in search query; expected backslash at end of input
- The query parser failed to interpret the ISO 8601 timestamp correctly

## Concepts
- CLI syntax error
- ISO 8601 parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
