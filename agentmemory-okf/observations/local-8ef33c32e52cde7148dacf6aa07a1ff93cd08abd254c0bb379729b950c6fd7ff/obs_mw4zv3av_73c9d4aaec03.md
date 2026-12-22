---
type: Error
title: SSH connection to 10.1.2.1 failed with permission denied
description: Root SSH authentication rejected; system diagnostics command could not execute
resource: agentmemory://observation/obs_mw4zv3av_73c9d4aaec03
tags: ["SSH authentication", "remote system diagnostics", "permission denied", "error"]
timestamp: 2026-11-06T13:12:26.739609+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

An SSH command to gather system diagnostics from root@10.1.2.1 failed because authentication was denied for both publickey and password methods. The ssh_askpass helper was also missing at /usr/X11R6/bin/ssh-askpass. No remote system information (uptime, zpool, failed units, network) was collected; exit code was 255.

## Facts
- Target: root@10.1.2.1 via SSH with ConnectTimeout=10
- Authentication denied for both publickey and password methods
- ssh_askpass errors: /usr/X11R6/bin/ssh-askpass not found
- Exit code 255; no command output retrieved from remote host
- Intended remote checks: uptime, zpool health, failed systemd units, network interfaces and default route

## Concepts
- SSH authentication
- remote system diagnostics
- permission denied

_Importance: 5 · Confidence: 1_
