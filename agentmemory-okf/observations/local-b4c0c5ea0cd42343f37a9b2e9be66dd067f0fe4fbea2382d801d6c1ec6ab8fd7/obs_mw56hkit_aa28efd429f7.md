---
type: CommandRun
title: Network probe of 10.1.2.1: SMB ports closed, SSH and 8006 open
description: Port scan plus local interface/routing/SMB share diagnostics from macOS host
resource: agentmemory://observation/obs_mw56hkit_aa28efd429f7
tags: ["network port probing with netcat", "nc -z port scan", "SMB/CIFS port 445", "Proxmox port 8006", "routing table inspection netstat -rn", "ifconfig interface diagnostics", "smbutil statshares", "网络端口探测", "commandrun"]
timestamp: 2026-11-06T16:17:53.187803+00:00
source: agentmemory
session_id: local-b4c0c5ea0cd42343f37a9b2e9be66dd067f0fe4fbea2382d801d6c1ec6ab8fd7
importance: 5
confidence: 1
---
# Summary

Probed the gateway/server at 10.1.2.1 to diagnose connectivity. SMB ports 445 and 139 are refused, ruling out Samba/Windows file sharing on that host, while SSH (22) and port 8006 are reachable — consistent with a Proxmox VE or similar Linux appliance. The client is 10.1.2.7 on en0 with default gateway 10.1.2.1 and no SMB shares currently mounted locally.

## Facts
- 10.1.2.1 TCP 445: Connection refused (rc=1)
- 10.1.2.1 TCP 139: Connection refused (rc=1)
- 10.1.2.1 TCP 22 (ssh): connection succeeded (rc=0)
- 10.1.2.1 TCP 8006 (Proxmox web UI): connection succeeded (rc=0)
- Local host en0 IP is 10.1.2.7/24 (broadcast 10.1.2.255)
- Default route via en0 gateway 10.1.2.1; secondary default via en1 gateway 192.168.88.1
- Routes: 10.1.1/24 via 10.1.2.1 (en0); 10.1.3/24 via 192.168.88.2 (en1)
- smbutil statshares -a shows no mounted SMB shares; pgrep smb returned no processes
- 7 terminal commands executed in 0.76s via hermes_tools terminal inside execute_code, exit_code 0

## Concepts
- network port probing with netcat
- nc -z port scan
- SMB/CIFS port 445
- Proxmox port 8006
- routing table inspection netstat -rn
- ifconfig interface diagnostics
- smbutil statshares
- 网络端口探测

_Importance: 5 · Confidence: 1_
