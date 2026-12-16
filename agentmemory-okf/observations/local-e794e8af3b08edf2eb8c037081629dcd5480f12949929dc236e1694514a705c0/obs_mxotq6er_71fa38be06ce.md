---
type: Error
title: execute_code tool execution blocked
description: Security policy violation in unattended session
resource: agentmemory://observation/obs_mxotq6er_71fa38be06ce
tags: ["security policy", "unattended session", "arbitrary code execution", "shell command injection prevention", "error"]
timestamp: 2026-12-15T14:55:45.651839+00:00
source: agentmemory
session_id: local-e794e8af3b08edf2eb8c037081629dcd5480f12949929dc236e1694514a705c0
importance: 5
confidence: 1
---
# Summary

An attempt to run a complex Python script containing multiple shell diagnostic commands was blocked by the system's security layer. The system prevents unattended execution of code that could bypass shell-string approval checks.

## Facts
- The `execute_code` tool was blocked due to security restrictions regarding arbitrary local Python execution.
- The execution was flagged because it was triggered by a Hermes turn without direct user approval for single-query mode.
- The attempted code tried to run a series of diagnostic shell commands (git status, process lists, log tails, and window positions) via `hermes_tools.terminal`.

## Concepts
- security policy
- unattended session
- arbitrary code execution
- shell command injection prevention

## Files
- `~/Work/OpenWarp`
- `~/Library/Logs/warp-oss.log`

_Importance: 5 · Confidence: 1_
