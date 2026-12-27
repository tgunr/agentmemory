---
type: CommandRun
title: Diagnosed missing mcp-agentmemory systemd user unit
description: SSH diagnostic on 10.1.2.1 inspected process cgroup and queried the corresponding user service
resource: agentmemory://observation/obs_mxvxytlg_20a46c651cb3
tags: ["SSH BatchMode diagnostics", "Linux cgroup inspection", "systemd user services", "mcp-agentmemory", "commandrun"]
timestamp: 2026-12-20T14:28:50.643445+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

A remote diagnostic inspected the cgroup for PID 2060078 and identified an mcp-agentmemory service unit. The subsequent user-systemd status lookup failed because systemd could not find that unit, indicating a possible mismatch between the cgroup service name/location and the active user-systemd unit namespace.

## Facts
- Executed an SSH command with BatchMode=yes to 10.1.2.1 and read /proc/2060078/cgroup.
- Cgroup path reported as 0::/user.slice/user-501.slice/user@501.service/app.slice/mcp-agentmemory.service.
- The derived systemctl --user status command returned: Unit mcp-agentmemory.service could not be found.
- The SSH command completed with exit_code 0 and captured 134 bytes of output.

## Concepts
- SSH BatchMode diagnostics
- Linux cgroup inspection
- systemd user services
- mcp-agentmemory

_Importance: 4 · Confidence: 1_
