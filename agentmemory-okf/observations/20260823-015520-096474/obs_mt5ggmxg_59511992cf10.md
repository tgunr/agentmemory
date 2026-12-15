---
type: CommandRun
title: Check SSH daemon listening status and port configuration
description: Investigating active SSH connections and port binding
resource: agentmemory://observation/obs_mt5ggmxg_59511992cf10
tags: ["sshd configuration", "network listening sockets", "TCP port 22", "commandrun"]
timestamp: 2026-08-23T06:57:58.801188+00:00
source: agentmemory
session_id: 20260823_015520_096474
importance: 3
confidence: 1
---
# Summary

The system executed diagnostic commands to verify the SSH daemon's configuration and network state. It confirmed that SSH is running on the default port 22 and identified existing established connections.

## Facts
- sshd is listening on port 22 for both IPv4 (*.22) and IPv6 (*.22)
- /etc/ssh/sshd_config shows Port 22 is commented out, implying default usage
- There are active ESTABLISHED connections on port 22 from various IP addresses

## Concepts
- sshd configuration
- network listening sockets
- TCP port 22

## Files
- `/etc/ssh/sshd_config`

_Importance: 3 · Confidence: 1_
