---
type: Error
title: execute_code execution blocked
description: Security violation in unattended session
resource: agentmemory://observation/obs_mxov4rwf_99a65b249610
tags: ["security policy enforcement", "subprocess execution", "unattended session restrictions", "shell injection prevention", "error"]
timestamp: 2026-12-15T15:35:06.303077+00:00
source: agentmemory
session_id: local-23f5ce93eec3a5b6dddcd95c86690d56d9b2fb995c4de2080931d39792e174eb
importance: 6
confidence: 1
---
# Summary

The agent attempted to run a Python script that combined data processing with a shell command via subprocess to count lines in a markdown file. The execution was blocked because the environment detected a security risk associated with running arbitrary subprocess calls during an unattended session.

## Facts
- The tool call `execute_code` was blocked by the system security policy.
- The code attempted to use `subprocess.run` to execute a shell command (`wc -l`) on a markdown file.
- Reason for block: `execute_code` runs arbitrary local Python which can bypass shell-string approval checks, and it was initiated in an unattended Hermes turn.
- Target file involved: /Users/davec/.hermes/kanban/workspaces/t_168f9643/channel-priority-and-30-day-plan.md

## Concepts
- security policy enforcement
- subprocess execution
- unattended session restrictions
- shell injection prevention

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_168f9643/channel-priority-and-30-day-plan.md`

_Importance: 6 · Confidence: 1_
