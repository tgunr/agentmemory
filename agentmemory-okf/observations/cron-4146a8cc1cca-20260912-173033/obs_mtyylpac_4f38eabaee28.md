---
type: CommandRun
title: Himalaya envelope list command failed
description: Attempting to list emails after a specific timestamp
resource: agentmemory://observation/obs_mtyylpac_4f38eabaee28
tags: ["CLI query syntax", "email envelope filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T22:31:07.325973+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_173033
importance: 3
confidence: 1
---
# Summary

An attempt to list email envelopes using the himalaya CLI failed due to a malformed search query syntax. The error indicates that the 'after' operator cannot be followed directly by the timestamp without proper query structure.

## Facts
- Command: himalaya envelope list --account default after "2026-09-12 22:01:15"
- Error: Syntax error in search query; expected 'and', 'or', or end of input
- The parser failed at the timestamp component of the query

## Concepts
- CLI query syntax
- email envelope filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
