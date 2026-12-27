---
type: CommandRun
title: himalaya email search query parse error
description: Terminal command searched for deadline emails in default and gmail accounts
resource: agentmemory://observation/obs_mxzc7ili_e63997df66f7
tags: ["himalaya email CLI", "email search query parsing", "cron task", "commandrun"]
timestamp: 2026-12-22T23:30:49.446897+00:00
source: agentmemory
session_id: local-d8ee819fc1fb27e86abce44d312a8c85bcae1395aa09017caac238d615eb8b79
importance: 4
confidence: 1
---
# Summary

A terminal command searched two himalaya email accounts for messages containing "deadline" in the body. The search failed because the query used uppercase `BODY` while the parser requires lowercase `body`. Both accounts produced the same syntax error, indicating a query language case-sensitivity issue rather than an account-specific problem.

## Facts
- Command used himalaya envelope search with query `BODY deadline --page-size 15`
- Parser rejected `BODY` uppercase; expects lowercase `body` keyword
- Both `default` and `gmail` accounts returned identical parse errors
- Exit code was 0 despite himalaya reporting query parse errors
- Task ID: cron:4146a8cc1cca:aae558cded044b63a3b178c239e9106a

## Concepts
- himalaya email CLI
- email search query parsing
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
