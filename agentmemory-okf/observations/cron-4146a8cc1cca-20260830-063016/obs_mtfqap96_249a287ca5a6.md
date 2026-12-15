---
type: Error
title: execute_code blocked for cron/automated task
description: Attempted to write timestamp to local file via Python execution
resource: agentmemory://observation/obs_mtfqap96_249a287ca5a6
tags: ["security policy", "arbitrary code execution", "cron job approval", "subprocess bypass", "error"]
timestamp: 2026-08-30T11:30:59.799123+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_063016
importance: 5
confidence: 1
---
# Summary

An attempt to automate a timestamp update using arbitrary Python code failed due to security restrictions against unapproved subprocess/local execution. The system requires using specific tools or explicitly configuring cron approval settings to allow such operations.

## Facts
- The user attempted to use `execute_code` to run a Python script that writes a timestamp to `/Users/davec/.hermes/email-triage-lastrun.txt`
- The execution was blocked by a security policy
- Error message indicates `execute_code` is restricted because it allows arbitrary local Python/subprocess calls that bypass shell checks
- Policy suggests using standard tools or adjusting `approvals.cron_mode` for trusted profiles

## Concepts
- security policy
- arbitrary code execution
- cron job approval
- subprocess bypass

## Files
- `/Users/davec/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
