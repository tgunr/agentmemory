---
type: CommandRun
title: SSH into pve.local to list agentmemory hook scripts
description: Ran terminal command via hermes_tools execute_code tool on remote Proxmox host
resource: agentmemory://observation/obs_mxvy7mvy_276631d186f2
tags: ["SSH remote command execution", "shell scripts", "directory listing", "hermes_tools terminal", "commandrun"]
timestamp: 2026-12-20T14:35:41.854229+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

An SSH command was executed remotely on pve.local to inspect the agentmemory-hooks directory. The listing confirmed the presence of several shell scripts including agentmemory-wrapper.sh and agentmemory-stop.sh. The command succeeded, verifying remote access and the expected hook files are present on the target host.

## Facts
- SSH connected to davec@pve.local with BatchMode=yes and ConnectTimeout=6
- Listed contents of /beta/ai/agentmemory-hooks/ using ls | head -5
- Directory contains: agentmemory-standalone.sh, agentmemory-stop.sh, #agentmemory-wrapper.sh#, agentmemory-wrapper.sh
- Command exited with code 0 and returned 97 bytes of output
- Task ID: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14

## Concepts
- SSH remote command execution
- shell scripts
- directory listing
- hermes_tools terminal

## Files
- `/beta/ai/agentmemory-hooks/agentmemory-standalone.sh`
- `/beta/ai/agentmemory-hooks/agentmemory-stop.sh`
- `/beta/ai/agentmemory-hooks/agentmemory-wrapper.sh`
- `/beta/ai/agentmemory-hooks/#agentmemory-wrapper.sh#`

_Importance: 3 · Confidence: 1_
