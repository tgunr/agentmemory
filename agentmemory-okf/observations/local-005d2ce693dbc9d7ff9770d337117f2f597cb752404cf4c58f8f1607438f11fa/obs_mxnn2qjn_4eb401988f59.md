---
type: Error
title: execute_code execution blocked in cron job
description: Security policy prevents arbitrary Python execution in unattended sessions
resource: agentmemory://observation/obs_mxnn2qjn_4eb401988f59
tags: ["security policy", "unattended session", "cron mode approvals", "arbitrary code execution", "error"]
timestamp: 2026-12-14T19:01:48.131172+00:00
source: agentmemory
session_id: local-005d2ce693dbc9d7ff9770d337117f2f597cb752404cf4c58f8f1607438f11fa
importance: 6
confidence: 1
---
# Summary

An attempt to use `execute_code` to inspect local JSON files containing email inbox data failed because the execution environment is running in a non-interactive cron mode. The system requires either using standard file-reading tools or configuring `approvals.cron_mode` to allow such executions.

## Facts
- The tool call `execute_code` was blocked by the system's security policy.
- Reason: `execute_code` can run arbitrary local Python and subprocess calls, which is prohibited in unattended cron jobs.
- The intended script was attempting to parse and print email envelope data from `/tmp/hermes-verify-inbox-default.json` and `/tmp/hermes-verify-inbox-gmail.json`.

## Concepts
- security policy
- unattended session
- cron mode approvals
- arbitrary code execution

## Files
- `/tmp/hermes-verify-inbox-default.json`
- `/tmp/hermes-verify-inbox-gmail.json`

_Importance: 6 · Confidence: 1_
