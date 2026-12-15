---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list envelopes after a specific timestamp
resource: agentmemory://observation/obs_mtrmyzs3_8b151021d633
tags: ["CLI query syntax", "email parsing error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T19:31:08.828188+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_143028
importance: 2
confidence: 1
---
# Summary

An attempt to list email envelopes using the Himalaya CLI failed because the 'after' query syntax was incorrectly formatted or incomplete. The parser expected a backslash or further input at the end of the timestamp.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-07T19:00:57 2&>1
- The tool failed due to a parsing error in the search query
- Error message: "found end of input expected backslash"

## Concepts
- CLI query syntax
- email parsing error
- himalaya CLI

_Importance: 2 · Confidence: 1_
