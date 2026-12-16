---
type: Error
title: Himalaya CLI search query syntax error
description: Failed email search using 'himalaya envelope search'
resource: agentmemory://observation/obs_mxox9v60_74be46eb775e
tags: ["CLI syntax error", "email search query", "himalaya envelope", "error"]
timestamp: 2026-12-15T16:35:03.048401+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 3
confidence: 1
---
# Summary

An attempt to search for emails with the subject "action required" via the Himalaya CLI failed because the query syntax was invalid. The tool requires explicit operators or spaces to distinguish between filter terms.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --page-size 100 --json "subject action required"
- Error: cannot parse search emails query `subject action required`
- Root cause: missing space or logical operator between filters; parser found 'r' where it expected space, 'and', 'or', or end of input

## Concepts
- CLI syntax error
- email search query
- himalaya envelope

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
