---
type: Error
title: execute_code blocked by security policy in unattended cron session
description: Security restriction prevents arbitrary Python/subprocess in cron jobs without user approval
resource: agentmemory://observation/obs_mxzb5ar9_cde1f10faec7
tags: ["security sandbox", "execute_code restriction", "cron unattended execution", "approvals.cron_mode", "error"]
timestamp: 2026-12-22T23:01:06.357251+00:00
source: agentmemory
session_id: local-d0cb2127e55a5f9f17fd4bd896bdb713218afbe232ea424ce7101bdf0d0a3602
importance: 5
confidence: 1
---
# Summary

An execute_code call was blocked by the security sandbox because it would run arbitrary local Python with subprocess calls in an unattended cron session where no user is present to approve. The code intended to inspect the Hermes configuration directory (~/.hermes), cron directory, and check for gws/himalaya binaries. The system recommends using normal tools instead or explicitly setting approvals.cron_mode: approve for trusted cron profiles.

## Facts
- Tool: execute_code, status: error, is_error: true
- Error: BLOCKED - execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run unattended without a user present to approve execution
- Blocked code attempted to list ~/.hermes, ~/.hermes/cron, check for gws/himalaya binaries, and grep 'home' in ~/.hermes/config.yaml
- Resolution: use normal tools instead, or set approvals.cron_mode: approve only if this cron profile is intentionally trusted
- Duration: 69ms, tool_calls_made: 0

## Concepts
- security sandbox
- execute_code restriction
- cron unattended execution
- approvals.cron_mode

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/cron`

_Importance: 5 · Confidence: 1_
