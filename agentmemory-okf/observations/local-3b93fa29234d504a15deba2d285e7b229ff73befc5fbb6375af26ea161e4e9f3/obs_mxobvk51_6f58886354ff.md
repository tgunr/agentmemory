---
type: Error
title: execute_code execution blocked by security policy
description: Security violation in unattended cron job
resource: agentmemory://observation/obs_mxobvk51_6f58886354ff
tags: ["security policy enforcement", "unattended execution restriction", "subprocess security", "cron job restrictions", "error"]
timestamp: 2026-12-15T06:36:03.637370+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 5
confidence: 1
---
# Summary

An attempt to run a Python script via execute_code was blocked by the system's security policy. The policy prevents unattended cron jobs from executing code that uses subprocesses to bypass safety checks.

## Facts
- Tool: execute_code
- Error: BLOCKED due to arbitrary local Python and subprocess calls
- Reason: Unattended cron jobs are restricted from running code that bypasses shell-string approval checks
- Attempted action: Listing ~/.hermes directory and searching for 'himalaya' or 'nc' processes using subprocess

## Concepts
- security policy enforcement
- unattended execution restriction
- subprocess security
- cron job restrictions

_Importance: 5 · Confidence: 1_
