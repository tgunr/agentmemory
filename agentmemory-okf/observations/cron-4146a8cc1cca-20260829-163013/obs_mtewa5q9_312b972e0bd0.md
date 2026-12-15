---
type: Error
title: execute_code blocked by security policy
description: Attempt to write timestamp to file via arbitrary Python execution
resource: agentmemory://observation/obs_mtewa5q9_312b972e0bd0
tags: ["security policy", "arbitrary code execution", "approval workflows", "cron_mode", "error"]
timestamp: 2026-08-29T21:30:46.014216+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_163013
importance: 5
confidence: 1
---
# Summary

An attempt was made to log a timestamp to a file using a Python script within the execute_code tool. This was blocked by the system's security policy to prevent unapproved subprocess calls and unauthorized background execution.

## Facts
- The user attempted to use execute_code to run a Python script that writes to /Users/davec/.hermes/email-triage-lastrun.txt
- The execution was blocked because execute_code allows arbitrary local Python and subprocess calls which bypass shell-string approval checks
- The error message suggests using normal tools or configuring approvals.cron_mode for trusted profiles

## Concepts
- security policy
- arbitrary code execution
- approval workflows
- cron_mode

## Files
- `/Users/davec/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
