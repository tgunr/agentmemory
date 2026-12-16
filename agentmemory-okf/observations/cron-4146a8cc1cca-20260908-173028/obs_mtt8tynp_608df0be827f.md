---
type: CommandRun
title: Failed email search via Himalaya CLI
description: Attempting to list emails in INBOX sorted by date
resource: agentmemory://observation/obs_mtt8tynp_608df0be827f
tags: ["CLI syntax error", "email query parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T22:30:51.821931+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_173028
importance: 3
confidence: 1
---
# Summary

The attempt to list emails from the INBOX using the Himalaya CLI failed due to a query syntax error. The parser expected different keywords or specific positioning for the folder and date parameters.

## Facts
- Command used: himalaya envelope list --account default folder INBOX -s date -a 2026-09-08
- Error: Syntax error in query parsing
- Expected tokens 'from' or 'flag' were missing or improperly placed

## Concepts
- CLI syntax error
- email query parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
