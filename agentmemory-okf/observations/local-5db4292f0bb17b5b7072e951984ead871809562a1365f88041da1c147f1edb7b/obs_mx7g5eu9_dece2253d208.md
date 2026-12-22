---
type: CommandRun
title: Patched and ran Hermes triage verification script, SQL query failed
description: terminal command in /tmp with 300s timeout, exit code 1
resource: agentmemory://observation/obs_mx7g5eu9_dece2253d208
tags: ["SQL ambiguous column name", "Python sqlite3", "email triage verification", "column alias qualification", "commandrun"]
timestamp: 2026-12-03T11:03:36.801346+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A verification script was patched to qualify sender column references as a.address for four monitored email addresses, then executed. It emitted partial triage listing output before crashing with an ambiguous column error on subject in a SQL JOIN, meaning the query needs explicit table qualification for the subject column.

## Facts
- Patched /tmp/hermes-verify-triage-read.py replacing "sender LIKE" with "a.address LIKE" for four email domains: neesee@mac.com, kione9404@hotmail.com, dnpbastien57@gmail.com, barras@apple.com
- Script printed partial triage output: neesee (112 matches, repeated rowid=246854) and kione (3 matches, repeated rowid=235592) before crashing
- Failed with sqlite3.OperationalError: ambiguous column name: subject at line 71 in a SELECT joining message and subject tables
- duration_ms: 1582, exit_code: 1, is_error: true, task_id: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15
- cwd was /private/tmp; command combined a Python patch heredoc with script execution

## Concepts
- SQL ambiguous column name
- Python sqlite3
- email triage verification
- column alias qualification

## Files
- `/tmp/hermes-verify-triage-read.py`

_Importance: 5 · Confidence: 1_
