---
type: CommandRun
title: Himalaya envelope thread fails on raw email ID query
description: himalaya CLI email thread lookup rejected `112104` as invalid search query
resource: agentmemory://observation/obs_mtrhmgxx_4c2ed9888a44
tags: ["himalaya email CLI", "email thread query syntax", "commandrun"]
timestamp: 2026-09-07T17:01:26.458214+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 3
confidence: 1
---
# Summary

The user attempted to retrieve an email thread by numeric ID using himalaya's envelope thread command, but himalaya requires a structured search query (from, subject, date, etc.) rather than a bare email identifier. The command returned a parse error listing valid query operators, though the process exited with code 0.

## Facts
- Command: himalaya envelope thread --account default 112104
- Error: cannot parse search emails query `112104`
- himalaya expects filters like not, date, before, after, from, to, subject, body, flag, or nested filter — not a raw email ID
- Exit code was 0 despite the error output
- Command piped through grep -v to filter lines starting with dates

## Concepts
- himalaya email CLI
- email thread query syntax

_Importance: 3 · Confidence: 1_
