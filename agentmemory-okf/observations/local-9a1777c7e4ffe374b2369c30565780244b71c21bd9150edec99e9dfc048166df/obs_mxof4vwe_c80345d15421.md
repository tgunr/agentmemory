---
type: Error
title: execute_code blocked in cron session
description: Security policy violation during unattended execution
resource: agentmemory://observation/obs_mxof4vwe_c80345d15421
tags: ["unattended session security", "arbitrary code execution prevention", "cron job security policy", "approvals.cron_mode", "error"]
timestamp: 2026-12-15T08:07:17.630524+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 7
confidence: 1
---
# Summary

An attempt to run a Python script to inspect the ~/.hermes/cron directory failed because execute_code is restricted in unattended cron sessions. This is a security measure to prevent unapproved arbitrary code execution during automated tasks.

## Facts
- The tool call to execute_code was blocked by the system security policy.
- The error stems from the risk of arbitrary Python/subprocess execution in unattended cron jobs.
- Security policy requires setting approvals.cron_mode or using non-arbitrary tools for cron tasks.

## Concepts
- unattended session security
- arbitrary code execution prevention
- cron job security policy
- approvals.cron_mode

_Importance: 7 · Confidence: 1_
