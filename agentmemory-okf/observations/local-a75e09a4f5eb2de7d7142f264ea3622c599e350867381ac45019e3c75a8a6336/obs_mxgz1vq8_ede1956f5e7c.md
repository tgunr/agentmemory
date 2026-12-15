---
type: Error
title: execute_code blocked in unattended cron session
description: Security policy prevents arbitrary Python execution during cron jobs
resource: agentmemory://observation/obs_mxgz1vq8_ede1956f5e7c
tags: ["unattended session security", "arbitrary code execution prevention", "cron job restrictions", "security policy enforcement", "error"]
timestamp: 2026-12-10T03:02:40.352222+00:00
source: agentmemory
session_id: local-a75e09a4f5eb2de7d7142f264ea3622c599e350867381ac45019e3c75a8a6336
importance: 7
confidence: 1
---
# Summary

An attempt to run a Python script via `execute_code` during a cron job failed because the environment is an unattended session. The system security policy blocks arbitrary code execution in these contexts to prevent potential security bypasses.

## Facts
- The tool call `execute_code` was blocked by the system security policy.
- The error is triggered because `execute_code` allows subprocess calls that could bypass shell-string approval checks.
- Unattended cron sessions are restricted from using `execute_code` to prevent unapproved code execution.
- The user attempted to parse a JSON file at /Users/davec/.hermes/cache/spillover/call_5cf0264e6f11.txt to find specific date-related entries.

## Concepts
- unattended session security
- arbitrary code execution prevention
- cron job restrictions
- security policy enforcement

## Files
- `/Users/davec/.hermes/cache/spillover/call_5cf0264e6f11.txt`

_Importance: 7 · Confidence: 1_
