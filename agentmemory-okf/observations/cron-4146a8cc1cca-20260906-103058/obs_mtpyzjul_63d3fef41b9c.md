---
type: CommandRun
title: Himalaya email list command failed
description: Attempting to list emails from INBOX for 2026-09-06
resource: agentmemory://observation/obs_mtpyzjul_63d3fef41b9c
tags: ["CLI syntax error", "email client query parsing", "himalaya cli", "commandrun"]
timestamp: 2026-09-06T15:31:57.880168+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_103058
importance: 3
confidence: 1
---
# Summary

An attempt to list recent emails using the Himalaya CLI failed due to a syntax error in the search query. The parser specifically rejected the combination of the date and the ordering/limit flags.

## Facts
- Command used: himalaya envelope list --account default --folder INBOX date 2026-09-06 order by date desc -s 20
- Error: Parser failed to handle the query `date desc -s 20`
- Error detail: Expected space between sorters, date, from, to, or subject

## Concepts
- CLI syntax error
- email client query parsing
- himalaya cli

_Importance: 3 · Confidence: 1_
