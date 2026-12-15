---
type: Error
title: execute_code blocked by security policy
description: Unattended cron job attempt to run arbitrary Python code
resource: agentmemory://observation/obs_mxo7mqat_8b96215d3848
tags: ["security policy", "unattended session", "cron job security", "arbitrary code execution", "approvals.cron_mode", "error"]
timestamp: 2026-12-15T04:37:13.253598+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 7
confidence: 1
---
# Summary

An attempt to run a Python script via execute_code in an unattended cron session was intercepted by the security engine. The system prevents arbitrary code execution in these contexts to avoid bypasses of shell-string approval checks.

## Facts
- The tool call to execute_code was blocked by the system security layer.
- The block occurred because the execution was part of a cron job (unattended session) which prevents arbitrary local Python and subprocess calls.
- The blocked code was attempting to inspect ~/.hermes/cron and ~/.config/himalaya/config.toml.
- Policy suggests using normal tools or updating approvals.cron_mode if the profile is trusted.

## Concepts
- security policy
- unattended session
- cron job security
- arbitrary code execution
- approvals.cron_mode

## Files
- `~/.hermes/cron`
- `~/.config/himalaya/config.toml`

_Importance: 7 · Confidence: 1_
