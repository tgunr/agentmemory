---
type: Error
title: execute_code execution blocked
description: Security policy violation in unattended session
resource: agentmemory://observation/obs_mxon18gp_de73c39e1c52
tags: ["security policy", "unattended session execution", "arbitrary code execution prevention", "error"]
timestamp: 2026-12-15T11:48:24.217801+00:00
source: agentmemory
session_id: local-20ba62804c6a97c0e92dba227197edb88747b27537c6cf690809421c65123e5f
importance: 5
confidence: 1
---
# Summary

An attempt to list the current directory and files using Python's pathlib and os modules was blocked. The execution engine prevents arbitrary local Python execution in unattended sessions to mitigate security risks from bypassable shell-string checks.

## Facts
- The tool 'execute_code' was blocked by the system security policy.
- Reason: The code attempt was triggered by an automated turn (Hermes) without manual user approval for single-query mode.
- Attempted code: 'import pathlib, os; print(os.getcwd()); print(list(pathlib.Path('.'.iterdir())))'

## Concepts
- security policy
- unattended session execution
- arbitrary code execution prevention

_Importance: 5 · Confidence: 1_
