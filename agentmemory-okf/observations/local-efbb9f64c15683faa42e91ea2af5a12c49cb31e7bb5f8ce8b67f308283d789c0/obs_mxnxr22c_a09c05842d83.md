---
type: Error
title: execute_code blocked in cron session
description: Security restriction on arbitrary Python execution during unattended runs
resource: agentmemory://observation/obs_mxnxr22c_a09c05842d83
tags: ["unattended session security", "arbitrary code execution prevention", "cron mode approvals", "subprocess bypass", "error"]
timestamp: 2026-12-15T00:00:38.964595+00:00
source: agentmemory
session_id: local-efbb9f64c15683faa42e91ea2af5a12c49cb31e7bb5f8ce8b67f308283d789c0
importance: 7
confidence: 1
---
# Summary

An attempt to run a Python script containing terminal commands and file searches failed because `execute_code` is prohibited in unattended cron sessions to prevent unapproved subprocess execution. The system requires either using specific tools for these tasks or adjusting the security policy for the cron profile.

## Facts
- The tool execution was blocked by a security policy.
- `execute_code` is restricted in cron/unattended modes because it can bypass shell-string approval checks via subprocess calls.
- The attempted code was trying to list `himalaya` accounts, inspect `~/.config/himalaya/`, check `~/.hermes/cron`, and search for urgency/classifier scripts.
- Resolution requires using normal tools instead of `execute_code` or configuring `approvals.cron_mode`.

## Concepts
- unattended session security
- arbitrary code execution prevention
- cron mode approvals
- subprocess bypass

## Files
- `~/.config/himalaya/`
- `~/.hermes/cron`

_Importance: 7 · Confidence: 1_
