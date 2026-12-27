---
type: CommandRun
title: SSH to root@10.1.2.1 failed with permission denied
description: Remote Podman inspection could not execute due to SSH auth failure
resource: agentmemory://observation/obs_mw4zv3hl_b3fb92168347
tags: ["SSH authentication", "remote command execution", "Podman container inspection", "commandrun"]
timestamp: 2026-11-06T13:12:26.982583+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 4
confidence: 1
---
# Summary

An SSH command was run to inspect Podman containers and the storage driver on a remote host at 10.1.2.1, but authentication was rejected for both publickey and password methods. The ssh_askpass helper was also unavailable, preventing interactive password input. As a result, the remote inspection commands never executed.

## Facts
- Target host: 10.1.2.1, user: root
- SSH authentication rejected for publickey and password methods
- ssh_askpass missing at /usr/X11R6/bin/ssh-askpass
- Exit code 255; remote podman ps and podman info commands did not run

## Concepts
- SSH authentication
- remote command execution
- Podman container inspection

_Importance: 4 · Confidence: 1_
