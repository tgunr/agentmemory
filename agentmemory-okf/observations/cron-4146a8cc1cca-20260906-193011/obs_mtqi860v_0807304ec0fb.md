---
type: CommandRun
title: Failed envelope list command
description: Attempting to list emails using himalaya CLI
resource: agentmemory://observation/obs_mtqi860v_0807304ec0fb
tags: ["CLI syntax error", "himalaya CLI", "email envelope", "commandrun"]
timestamp: 2026-09-07T00:30:32.571588+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_193011
importance: 2
confidence: 1
---
# Summary

An attempt was made to list the last 50 email envelopes using the himalaya tool. The command failed because the tool interpreted 'limit 50' as a search query parameter rather than a CLI option, causing a parsing error.

## Facts
- Command executed: himalaya envelope list --account default limit 50
- The CLI failed to parse the 'limit 50' argument as part of the search query
- Error indicates 'limit' is not a valid search filter keyword

## Concepts
- CLI syntax error
- himalaya CLI
- email envelope

_Importance: 2 · Confidence: 1_
