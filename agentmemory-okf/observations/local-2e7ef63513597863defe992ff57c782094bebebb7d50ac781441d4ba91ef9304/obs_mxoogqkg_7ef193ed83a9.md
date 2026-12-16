---
type: Error
title: execute_code execution blocked
description: Security policy violation for arbitrary Python execution
resource: agentmemory://observation/obs_mxoogqkg_7ef193ed83a9
tags: ["security policy", "arbitrary code execution", "unattended session security", "workspace cleanup", "error"]
timestamp: 2026-12-15T12:28:27.136370+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

An attempt to clean up workspace directories and specific PHP files via execute_code was blocked by the security engine. The system requires manual approval or different tool usage for unattended Python execution to prevent unauthorized subprocess calls.

## Facts
- The attempt to run a Python script for workspace cleanup was blocked by the system.
- Reason for block: execute_code runs arbitrary local Python which can bypass shell-string approval checks.
- The execution was flagged because it was triggered by a Hermes turn without explicit user approval for single-query mode.
- Targeted files/dirs for removal included: site, site2, site2-pristine, live, test-env, __pycache__, and check-admin-lib.php.

## Concepts
- security policy
- arbitrary code execution
- unattended session security
- workspace cleanup

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5447eff8/check-admin-lib.php`
- `/tmp-check-admin-lib.php`

_Importance: 5 · Confidence: 1_
