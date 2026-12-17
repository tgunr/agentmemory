---
type: Error
title: execute_code blocked by security policy
description: Unattended cron job execution attempt failed
resource: agentmemory://observation/obs_mxqhz23a_a1385a56b0a2
tags: ["security policy", "subprocess execution", "unattended sessions", "cron job restrictions", "himalaya CLI", "error"]
timestamp: 2026-12-16T19:02:16.918668+00:00
source: agentmemory
session_id: local-50643462800369a60a251b9a0ae4b098eeca4414b6810f664ad145e3896c0ce9
importance: 7
confidence: 1
---
# Summary

An automated cron task attempted to execute a Python script that used subprocess to interact with the 'himalaya' CLI. The execution was blocked by the system's security policy regarding unattended sessions and arbitrary code execution.

## Facts
- The tool 'execute_code' was blocked because it attempted to run arbitrary local Python with subprocess calls.
- The specific command attempted to use 'himalaya' to read messages from an account via subprocess.
- The error indicates that cron jobs are restricted from running arbitrary code to prevent unapproved shell execution.

## Concepts
- security policy
- subprocess execution
- unattended sessions
- cron job restrictions
- himalaya CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 7 · Confidence: 1_
