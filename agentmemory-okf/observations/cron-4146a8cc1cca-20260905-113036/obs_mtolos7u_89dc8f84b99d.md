---
type: CommandRun
title: Failed email search via himalaya CLI
description: Attempted to list envelopes with JSON formatting and date filter
resource: agentmemory://observation/obs_mtolos7u_89dc8f84b99d
tags: ["CLI syntax error", "email filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T16:31:54.296288+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_113036
importance: 2
confidence: 1
---
# Summary

An attempt to fetch email envelopes using the Himalaya CLI failed due to a syntax error. The user mistakenly included command-line flags within the search query portion of the command, causing the parser to error out.

## Facts
- Command used: `himalaya envelope list --account default --format json after 2026-09-05`
- The CLI failed to parse the query because flags like `--format` were incorrectly included in the search query string
- The parser expected specific keywords: `not`, `date`, `before`, `after`, `from`, `to`, `subject`, `body`, or `flag`

## Concepts
- CLI syntax error
- email filtering
- himalaya CLI

_Importance: 2 · Confidence: 1_
