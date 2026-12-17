---
type: CommandRun
title: Gmail search via himalaya envelope failed
description: Attempted to list emails for 'default' and 'gmail' accounts
resource: agentmemory://observation/obs_mxqcnrmu_e0d54ca3f822
tags: ["CLI syntax error", "himalaya envelope", "email search query", "commandrun"]
timestamp: 2026-12-16T16:33:32.070158+00:00
source: agentmemory
session_id: local-5070051a92c0c2cd53047ac9f370f31c1e5aa44d2648664fdc503ac8b8219753
importance: 3
confidence: 1
---
# Summary

An attempt to fetch today's emails using the 'himalaya' CLI tool failed due to a syntax error in the search query. It appears the tool distinguishes between command-line flags (like --folder) and the actual search query string, which currently incorrectly includes the flags.

## Facts
- Command used: himalaya envelope search --account [account] --folder INBOX date 2026-12-16 --page-size 60
- Error: cannot parse search emails query
- The parser failed because it encountered '--folder' where it expected search filters like 'date', 'from', or 'to'

## Concepts
- CLI syntax error
- himalaya envelope
- email search query

_Importance: 3 · Confidence: 1_
