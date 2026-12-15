---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list unseen envelopes for current date via terminal
resource: agentmemory://observation/obs_mtsfy2rm_d5be70391b8b
tags: ["CLI error", "sed syntax", "himalaya cli", "commandrun"]
timestamp: 2026-09-08T09:02:14.910154+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_040039
importance: 2
confidence: 1
---
# Summary

An attempt was made to list and filter email envelopes using the himalaya CLI and sed. The sed command was malformed with unbalanced braces, causing a syntax error.

## Facts
- Command used: himalaya envelope list --account default --flag unseen date 2026-09-08
- The command failed due to a syntax error in the sed script
- Error message: sed: 2: \"/^2026-09-08T/d;/^$/{:a ...\": unexpected EOF (pending }'s)

## Concepts
- CLI error
- sed syntax
- himalaya cli

_Importance: 2 · Confidence: 1_
