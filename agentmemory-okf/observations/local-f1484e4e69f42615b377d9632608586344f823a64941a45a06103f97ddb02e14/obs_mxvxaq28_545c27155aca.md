---
type: CommandRun
title: Inspected agentmemory logs and running processes
description: Ran terminal commands via execute_code to list log file sizes and check for iii/agentmemory processes
resource: agentmemory://observation/obs_mxvxaq28_545c27155aca
tags: ["log file management", "process monitoring", "agentmemory", "ディスク使用量", "commandrun"]
timestamp: 2026-12-20T14:10:06.318539+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Executed Python code using hermes_tools.terminal to list recent log files sorted by size and to grep for running iii, agentmemory, and standalone processes. The output revealed several multi-gigabyte uncompressed log files consuming significant disk space, alongside active iii and agentmemory-mcp processes. This matters because the large log files may indicate excessive logging or a runaway process that needs attention.

## Facts
- Logs directory ~/.agentmemory/logs contains large files: uncompressed .log files up to 19GB (agentmemory.stdout.20261215-031046.log) and 14.9GB (agentmemory.stdout.20261214-121119.log), plus compressed .log.gz files from 37MB to 60MB
- One uncompressed log from 2026-12-15 is 5.8GB (agentmemory.stdout.20261215-050513.log)
- Running processes include /Users/davec/.local/bin/iii with config /Volumes/AI/agentmemory/iii-config.yaml and multiple agentmemory-mcp/node/npm processes
- Command completed successfully with exit code 0, capturing 2696 bytes of output

## Concepts
- log file management
- process monitoring
- agentmemory
- ディスク使用量

## Files
- `/Users/davec/.agentmemory/logs/agentmemory.stdout.20261215-031046.log`
- `/Users/davec/.agentmemory/logs/agentmemory.stdout.20261214-121119.log`
- `/Users/davec/.agentmemory/logs/agentmemory.stdout.20261215-050513.log`
- `/Volumes/AI/agentmemory/iii-config.yaml`

_Importance: 5 · Confidence: 1_
