---
type: CommandRun
title: Listed all SSH processes with full arguments
description: Ran ps -eo pid,args filtered for ssh to inspect active connections and agent state
resource: agentmemory://observation/obs_mtdb0zo8_efda90d826b7
tags: ["SSH multiplexing", "ControlMaster", "ControlPersist", "ssh-agent", "remote development", "Hermes agent", "commandrun"]
timestamp: 2026-08-28T18:48:00.149641+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The command enumerated running SSH-related processes to inspect active connections and agent state. It revealed two persistent SSH multiplexed (ControlMaster/ControlPersist) connections to local network hosts managed by the Hermes desktop agent, plus an ssh-agent and VS Code remote server, indicating an active remote development and SSH tunneling environment.

## Facts
- Command: ps -eo pid,args | grep -i "ssh" | grep -v grep | head -20
- PID 10190: persistent SSH master to davec@10.1.2.1 with ControlMaster=auto, ControlPersist=300, BatchMode=yes, StrictHostKeyChecking=accept-new, ConnectTimeout=15
- PID 10214: persistent SSH master to davec@192.168.88.128 with same multiplexing options
- ControlPath sockets stored under /Users/davec/.hermes/desktop-ssh/
- ssh-agent running at PID 3111
- Hermes agent background processes and snap temp files under /tmp/hermes-snap-*.sh active
- VS Code remote SSH server process detected (output truncated, secret redacted)

## Concepts
- SSH multiplexing
- ControlMaster
- ControlPersist
- ssh-agent
- remote development
- Hermes agent

## Files
- `/Users/davec/.hermes/desktop-ssh/b7f3532a6f57432d.sock`
- `/Users/davec/.hermes/desktop-ssh/eb36952b009b3866.sock`
- `/tmp/hermes-snap-fddd88035f85.sh`
- `/tmp/ssh-wrap.log`
- `/tmp/hermes-app.log`

_Importance: 5 · Confidence: 1_
