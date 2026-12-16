---
type: Error
title: Tool Execution Blocked: execute_code security policy
description: Attempted to run Python code with terminal subprocesses in a cron job
resource: agentmemory://observation/obs_mxonhfpn_6dac46bc9e58
tags: ["security policy", "unattended session", "cron mode", "subprocess bypass", "himalaya CLI", "error"]
timestamp: 2026-12-15T12:01:00.107993+00:00
source: agentmemory
session_id: local-9e27fb11fdf2ef9d17433c21330bf45e8b8664d3c0a8ae378db6a44a3ff408a3
importance: 7
confidence: 1
---
# Summary

An attempt to use execute_code to run shell commands via Python was blocked because the task is running in a cron context. The system prevents arbitrary subprocess calls in unattended sessions to mitigate security risks.

## Facts
- The execute_code tool was blocked by the system security policy.
- The block is due to the tool's ability to run arbitrary local Python and bypass shell-string approval checks via subprocess calls.
- The execution context was an unattended cron job, which triggers stricter security constraints.
- The code attempted to inspect 'himalaya' CLI versions, accounts, and config files in ~/.config/himalaya/config.toml.

## Concepts
- security policy
- unattended session
- cron mode
- subprocess bypass
- himalaya CLI

## Files
- `~/.config/himalaya/config.toml`

_Importance: 7 · Confidence: 1_
