---
type: Error
title: execute_code blocked by security policy
description: Attempted to write a timestamp to a local file via arbitrary Python execution
resource: agentmemory://observation/obs_mtev7l5d_b9b30d4f9dea
tags: ["security policy", "arbitrary code execution", "tool security constraints", "cron mode approval", "error"]
timestamp: 2026-08-29T21:00:46.413648+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_160011
importance: 5
confidence: 1
---
# Summary

An attempt was made to record a last-run timestamp in a local text file using a Python script executed through the `execute_code` tool. The system blocked this action due to security restrictions against arbitrary code execution that can bypass shell-string checks.

## Facts
- The user attempted to use `execute_code` to run a Python script that calls `write_file`.
- The operation was blocked because `execute_code` allows arbitrary local Python and subprocess calls.
- The error message suggests using standard tools or adjusting `approvals.cron_mode` for trusted cron profiles.

## Concepts
- security policy
- arbitrary code execution
- tool security constraints
- cron mode approval

## Files
- `/Users/davec/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
