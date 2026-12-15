---
type: CommandRun
title: Himalaya email search failure
description: Attempted to list emails with date and priority filters
resource: agentmemory://observation/obs_mtq26giu_4295c5babbc1
tags: ["CLI syntax error", "Email filtering", "himalaya cli", "commandrun"]
timestamp: 2026-09-06T17:01:19.009738+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_120011
importance: 3
confidence: 1
---
# Summary

An attempt to filter emails by date and priority using the Himalaya CLI failed due to a syntax error in the search query. The error indicates that the search parser does not support combining positional query arguments with CLI flags in the provided format.

## Facts
- Command used: himalaya envelope list --account default -f INBOX -s 50 "date 2026-09-06" -p 2
- Error: Parser failed to recognize the priority flag (-p) within the search query string
- The parser expected 'and', 'or', or end of input instead of the '-p' flag within the search context

## Concepts
- CLI syntax error
- Email filtering
- himalaya cli

_Importance: 3 · Confidence: 1_
