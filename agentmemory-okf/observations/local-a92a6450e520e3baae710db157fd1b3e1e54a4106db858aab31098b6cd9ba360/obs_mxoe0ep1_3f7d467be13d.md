---
type: Error
title: execute_code execution blocked by security policy
description: Security restriction on arbitrary Python execution in unattended cron sessions
resource: agentmemory://observation/obs_mxoe0ep1_3f7d467be13d
tags: ["security policy", "arbitrary code execution", "unattended sessions", "cron mode approvals", "error"]
timestamp: 2026-12-15T07:35:49.093025+00:00
source: agentmemory
session_id: local-a92a6450e520e3baae710db157fd1b3e1e54a4106db858aab31098b6cd9ba360
importance: 7
confidence: 1
---
# Summary

An attempt to run a Python script to inspect a cron jobs JSON file was blocked by the system's security policy. The policy prevents arbitrary code execution during unattended cron sessions to mitigate risks from subprocess calls.

## Facts
- The `execute_code` tool call was blocked to prevent arbitrary local Python execution.
- The error message cites security risks regarding subprocess calls and unattended cron jobs.
- The blocked code attempted to inspect `/Users/davec/.hermes/cron/jobs.json`.
- A configuration setting `approvals.cron_mode` exists to manage this behavior.

## Concepts
- security policy
- arbitrary code execution
- unattended sessions
- cron mode approvals

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 7 · Confidence: 1_
