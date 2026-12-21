---
type: Error
title: execute_code blocked in unattended cron mode
description: Attempt to read a spillover cache file via Python was rejected by approval policy
resource: agentmemory://observation/obs_mtpsk3xu_83c50a235662
tags: ["execute_code tool approval policy", "cron mode unattended execution", "approvals.cron_mode configuration", "spillover cache file reading", "sandboxed tool execution", "error"]
timestamp: 2026-09-06T12:31:59.647664+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_073042
importance: 5
confidence: 1
---
# Summary

The agent tried to inspect the first 500 characters of a spillover tool-output cache file at ~/.hermes/cache/spillover/chatcmpl-tool-8e9063bba0e9c142.txt using Python through execute_code. The hook blocked it because execute_code is disallowed in unattended cron profiles, where no user can approve arbitrary local code execution. The same file read would need to be done with a standard file-reading tool, or the cron profile's approvals.cron_mode must be deliberately set to approve.

## Facts
- Attempted code imported json and pathlib, opened Path.home() / '.hermes/cache/spillover/chatcmpl-tool-8e9063bba0e9c142.txt' and read the first 500 characters with repr()
- Result status was "error" with zero tool_calls_made and 0 duration
- Block reason: execute_code runs arbitrary local Python, including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve execution, so execute_code is blocked by default
- Remediation offered: use normal tools instead, or set approvals.cron_mode: approve only if the cron profile is intentionally trusted

## Concepts
- execute_code tool approval policy
- cron mode unattended execution
- approvals.cron_mode configuration
- spillover cache file reading
- sandboxed tool execution

## Files
- `~/.hermes/cache/spillover/chatcmpl-tool-8e9063bba0e9c142.txt`

_Importance: 5 · Confidence: 1_
