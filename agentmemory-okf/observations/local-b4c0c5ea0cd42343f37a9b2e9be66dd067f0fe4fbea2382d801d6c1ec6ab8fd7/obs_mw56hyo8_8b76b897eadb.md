---
type: CommandRun
title: Inspect Samba config, interfaces, and smbd status on 10.1.2.1
description: Remote SSH diagnostic via hermes_tools terminal
resource: agentmemory://observation/obs_mw56hyo8_8b76b897eadb
tags: ["Samba smb.conf", "bind interfaces only", "Samba 配置", "Samba 服务状态", "network interface inventory", "systemctl smbd status", "Podman bridge networks", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-11-06T16:18:11.523580+00:00
source: agentmemory
session_id: local-b4c0c5ea0cd42343f37a9b2e9be66dd067f0fe4fbea2382d801d6c1ec6ab8fd7
importance: 5
confidence: 1
---
# Summary

Remotely inspected Samba configuration and host networking on 10.1.2.1 to confirm which interfaces smbd binds to. Samba is restricted via "bind interfaces only = yes" to 127.0.0.0/8 plus eno1, eno2, eno3, and vmbr0, excluding podman bridges; smbd is running and healthy. Note eno1's 192.168.88.2/24 is DHCP-assigned, which could affect interface-based binding stability.

## Facts
- /etc/samba/smb.conf line 73: interfaces = 127.0.0.0/8 eno1 eno2 eno3 vmbr0
- /etc/samba/smb.conf line 74: bind interfaces only = yes
- No smb ports or hosts allow directives matched in smb.conf
- eno1: 192.168.88.2/24 (dynamic DHCP, valid_lft 1481sec)
- eno2: 10.1.2.1/24; eno3: 10.1.3.1/24; vmbr0: 10.1.1.1/24
- Podman bridges: podman0 10.88.0.1/16, podman8 10.89.7.1/24, podman7 10.89.6.1/24 (not in interfaces list)
- smbd.service active (running), enabled, since Fri 2026-11-06 07:36:35 CST (~2h41m), Main PID 9953, status "smbd: ready to serve connections..."
- ExecCondition /usr/share/samba/is-configured and update-apparmor-samba-profile both exited 0
- Exit code 0, 1 tool call, ~1.87s duration

## Concepts
- Samba smb.conf
- bind interfaces only
- Samba 配置
- Samba 服务状态
- network interface inventory
- systemctl smbd status
- Podman bridge networks
- SSH remote diagnostics

## Files
- `/etc/samba/smb.conf`

_Importance: 5 · Confidence: 1_
