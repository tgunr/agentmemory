---
type: CommandRun
title: Failed Himalaya email search query
description: Attempting to list emails in INBOX after a specific date
resource: agentmemory://observation/obs_mtscowtj_6d5e0ce6fec5
tags: ["CLI query syntax", "email filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T07:31:08.442775+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_023024
importance: 3
confidence: 1
---
# Summary

The user attempted to use command-line flags (--mailbox, after) as part of a search query string, but the himalaya CLI expects specific query syntax. The command failed because it could not parse the input as a valid filter.

## Facts
- Command used: himalaya envelope list --account default --mailbox INBOX after 2026-09-08
- Error: The parser failed to recognize the query structure
- Expected query terms: not, date, before, after, from, to, subject, body, flag, or nested filters

## Concepts
- CLI query syntax
- email filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
