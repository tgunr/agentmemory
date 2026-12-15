---
type: CommandRun
title: Failed Himalaya email search
description: Attempted to list unseen envelopes using command line flags
resource: agentmemory://observation/obs_mtrhlinz_15d761ac6594
tags: ["CLI syntax error", "email filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T17:00:42.041865+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 2
confidence: 1
---
# Summary

An attempt to list unseen emails using himalaya CLI flags failed because the tool expects a specific query syntax rather than standard CLI-style flags for filtering. The parser rejected the '--after' and '--flag' arguments.

## Facts
- Command used: himalaya envelope list --account default --after "2026-09-07" --flag "UNSEEN"
- Error: Parser failed to recognize '--after' and '--flag' as valid query syntax
- Expected query keywords: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI syntax error
- email filtering
- himalaya CLI

_Importance: 2 · Confidence: 1_
