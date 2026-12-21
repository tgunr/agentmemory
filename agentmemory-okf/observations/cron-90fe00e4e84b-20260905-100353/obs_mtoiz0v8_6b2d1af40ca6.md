---
type: Error
title: execute_code blocked Python SSH subprocess to pve.root
description: post_tool_call hook, arbitrary local Python rejected
resource: agentmemory://observation/obs_mtoiz0v8_6b2d1af40ca6
tags: ["execute_code sandbox", "subprocess blocking", "SSH remote execution", "cron approval mode", "shell command approval", "error"]
timestamp: 2026-09-05T15:15:53.247802+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

The execute_code sandbox rejected a Python snippet that would have run shell commands via subprocess over SSH to pve.root to aggregate CRITICAL log counts from syncoid logs. The block is enforced because cron jobs execute without a human present to approve shell-string execution, preventing unapproved remote command execution.

## Facts
- Tool execute_code returned status: error
- Blocked Python snippet used subprocess.run(shell=True) to SSH into pve.root
- Target command counted CRITICAL occurrences in /var/log/syncoid/*.log modified within last 10080 minutes (7 days)
- Block reason: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve, so the block applies
- Suggested remediation: use normal tools instead, or set approvals.cron_mode: approve if the cron profile is intentionally trusted
- tool_calls_made: 0, duration_seconds: 0

## Concepts
- execute_code sandbox
- subprocess blocking
- SSH remote execution
- cron approval mode
- shell command approval

_Importance: 5 · Confidence: 1_
