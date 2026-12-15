---
type: Error
title: execute_code execution blocked by security policy
description: Attempted to run Python code for data processing in an unattended cron session
resource: agentmemory://observation/obs_mxnqaamk_f42f6a1e1386
tags: ["security sandbox", "unattended execution", "cron job security", "arbitrary code execution", "error"]
timestamp: 2026-12-14T20:31:39.596763+00:00
source: agentmemory
session_id: local-341aff1d2d3fa9bb6d53d9f4786330597757e8e8d5cc3b741912040262c0a942
importance: 6
confidence: 1
---
# Summary

The agent tried to execute a Python script to inspect an inbox JSON file, but the request was blocked by the system's security sandbox for unattended sessions. This prevents arbitrary code execution that lacks real-time user approval in cron jobs.

## Facts
- The tool call attempted to parse and print contents of /tmp/hermes-verify-inbox-1.json
- The error was triggered because execute_code allows arbitrary local Python and subprocess calls which are restricted in unattended/cron modes
- Security policy requires using normal tools or adjusting approvals.cron_mode for such tasks

## Concepts
- security sandbox
- unattended execution
- cron job security
- arbitrary code execution

## Files
- `/tmp/hermes-verify-inbox-1.json`

_Importance: 6 · Confidence: 1_
