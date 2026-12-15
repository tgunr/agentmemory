---
type: Error
title: execute_code blocked by security policy
description: Security restriction on arbitrary local Python execution
resource: agentmemory://observation/obs_mxnrwqab_fe462f91ad2e
tags: ["security policy", "unattended session", "subprocess execution", "single-query mode", "error"]
timestamp: 2026-12-14T21:17:05.939490+00:00
source: agentmemory
session_id: local-04162927f697bab70c59f4805d93a3b31619da0723b3c1aaed4ff19596f246e3
importance: 5
confidence: 1
---
# Summary

The agent attempted to list files and count lines in a specific directory using Python subprocesses within the execute_code tool. The system blocked this action because execute_code is restricted in unattended sessions when it bypasses shell-string approval checks.

## Facts
- Tool 'execute_code' was blocked due to security policy.
- The error is triggered because the code attempt included subprocess calls via 'hermes_tools.terminal'.
- The execution was flagged as an unattended session (Hermes turn) without explicit user approval for single-query mode.
- Attempted to run: ls -la /Users/davec/Desktop/DXF/cost/ && wc -l /Users/davec/Desktop/DXF/cost/*.py

## Concepts
- security policy
- unattended session
- subprocess execution
- single-query mode

## Files
- `/Users/davec/Desktop/DXF/cost/`

_Importance: 5 · Confidence: 1_
