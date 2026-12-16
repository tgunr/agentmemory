---
type: CommandRun
title: Failed Himalaya email search
description: Attempted to fetch email thread via terminal
resource: agentmemory://observation/obs_mtrugxt9_531eecc5cf04
tags: ["CLI error handling", "email search syntax", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T23:01:03.402467+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 3
confidence: 1
---
# Summary

An attempt to retrieve a specific email thread using the Himalaya CLI failed because the thread ID was passed as a raw query string that doesn't match expected search syntax. The command failed to parse the numeric identifier as a valid search filter.

## Facts
- Command used: `himalaya envelope thread --account default 112107`
- The query `112107` failed parsing
- Error message indicates expected search operators: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI error handling
- email search syntax
- himalaya CLI

_Importance: 3 · Confidence: 1_
