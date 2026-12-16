---
type: CommandRun
title: Failed envelope listing with himalaya
description: Attempted to list envelopes using incorrect CLI syntax
resource: agentmemory://observation/obs_mtq6j9fo_718e9d23cc77
tags: ["CLI syntax error", "himalaya CLI", "email client CLI", "commandrun"]
timestamp: 2026-09-06T19:03:14.814336+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_140024
importance: 2
confidence: 1
---
# Summary

An attempt was made to list the most recent 20 envelopes using the himalaya CLI, but the command failed because the --limit flag was incorrectly interpreted as a search query parameter. This indicates a syntax error in the tool usage for the himalaya CLI.

## Facts
- Command executed: himalaya envelope list --account default --limit 20
- Error: The CLI failed to parse the --limit flag as part of the search email query
- Expected search parameters: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI syntax error
- himalaya CLI
- email client CLI

_Importance: 2 · Confidence: 1_
