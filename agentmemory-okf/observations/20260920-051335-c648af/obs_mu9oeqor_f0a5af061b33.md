---
type: CommandRun
title: SSH hermes cron check failed: command not found on pro.local
description: Ran hermes cron list and --help via SSH; hermes not installed on remote host
resource: agentmemory://observation/obs_mu9oeqor_f0a5af061b33
tags: ["SSH remote command execution", "CLI not found / PATH issue", "hermes cron management", "commandrun"]
timestamp: 2026-09-20T10:31:14.327850+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 3
confidence: 1
---
# Summary

An SSH command was sent to pro.local to list hermes cron jobs and view help, but the hermes CLI is not installed or not in PATH on the remote host, causing both commands to fail with command not found. The exit code was 0 even though the commands did not execute, so callers should not rely on exit code alone. Hermes must be installed on pro.local before cron management can be performed.

## Facts
- Executed ssh to pro.local with ConnectTimeout=5 and BatchMode=yes
- Remote commands: hermes cron list 2>&1 and hermes cron --help 2>&1 | head -20
- Both commands failed with zsh:1: command not found: hermes
- Exit code reported as 0 despite command not found errors
- Working directory was /Users/davec/.hermes

## Concepts
- SSH remote command execution
- CLI not found / PATH issue
- hermes cron management

_Importance: 3 · Confidence: 1_
