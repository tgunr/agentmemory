---
type: CommandRun
title: Remote systemd user unit inspection via SSH
description: Ran a BatchMode SSH diagnostic to 10.1.2.1 to list user units and unit files matching agent/compose patterns
resource: agentmemory://observation/obs_mxvxyotu_2cd95299b86b
tags: ["systemd user units", "SSH BatchMode", "remote service discovery", "agentmemory mount", "ssh-agent and gpg-agent sockets", "commandrun"]
timestamp: 2026-12-20T14:28:44.464900+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 2
confidence: 1
---
# Summary

A diagnostic SSH command inspected remote user-level systemd units on 10.1.2.1. It found an agentmemory mount and several agent sockets, along with generated authentication-agent services, helping map running remote services and autostart configuration.

## Facts
- Executed via execute_code using hermes_tools.terminal with ssh -o BatchMode=yes to 10.1.2.1.
- Remote command exported XDG_RUNTIME_DIR=/run/user/$(id -u), listed active user systemd units, listed installed user unit files, and checked ~/.config/systemd/user with grep filters for iii, agent, and compose.
- Output showed alpha-data-agentmemory.mount loaded active and mounted at /alpha/data/agentmemory.
- Output showed ssh-agent.socket and gcr-ssh-agent.socket listening, plus multiple gpg-agent sockets active or listening.
- Output listed generated autostart services for a geoclue demo agent and a polkit mate authentication agent, with gcr-ssh-agent.service enabled and gpg-agent.service and ssh-agent.service static.
- Command exited with code 0 in 2.08 seconds and captured 2501 bytes of output.

## Concepts
- systemd user units
- SSH BatchMode
- remote service discovery
- agentmemory mount
- ssh-agent and gpg-agent sockets

## Files
- `/alpha/data/agentmemory`

_Importance: 2 · Confidence: 1_
