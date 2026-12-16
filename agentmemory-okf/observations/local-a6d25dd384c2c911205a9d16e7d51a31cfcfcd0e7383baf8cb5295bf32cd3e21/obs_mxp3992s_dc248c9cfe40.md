---
type: CommandRun
title: Himalaya email search command failed
description: Attempting to find password reset emails via terminal
resource: agentmemory://observation/obs_mxp3992s_dc248c9cfe40
tags: ["CLI syntax error", "himalaya email client", "email search query", "commandrun"]
timestamp: 2026-12-15T19:22:32.116024+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 3
confidence: 1
---
# Summary

The user attempted to search for specific emails using the himalaya CLI tool to locate a password reset message. The command failed because the search parameters and flags were incorrectly formatted for the himalaya query parser.

## Facts
- Command used: himalaya envelope search with filters 'from no-reply@carltontc.com' and subject 'Reset your Carlton TC password'
- The search failed due to a syntax error in the query parser
- Error message indicates the parser expected 'and', 'or', or end of input when encountering the '-s' flag within the query string

## Concepts
- CLI syntax error
- himalaya email client
- email search query

_Importance: 3 · Confidence: 1_
