---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails after a specific date
resource: agentmemory://observation/obs_mtrsc9an_3febc602fa40
tags: ["command line interface error", "email query syntax", "himalaya cli", "commandrun"]
timestamp: 2026-09-07T22:01:25.772114+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_170054
importance: 2
confidence: 1
---
# Summary

The attempt to list emails using the --after flag failed because the command syntax for the query was incorrect. The tool expects specific search keywords rather than raw flag arguments in that position.

## Facts
- Command: himalaya envelope list --account default --after 2026-09-06
- Error: Invalid query syntax for the --after flag
- Expected keywords: not, date, before, after, from, to, subject, body, flag

## Concepts
- command line interface error
- email query syntax
- himalaya cli

_Importance: 2 · Confidence: 1_
