---
type: CommandRun
title: Verify wait-for-smb-nics.sh and systemd integration
description: Testing script reliability and smbd service lifecycle
resource: agentmemory://observation/obs_mw56lzq2_13054acf77c1
tags: ["systemd ExecStartPre", "network interface availability", "Samba service management", "shell script timeout handling", "commandrun"]
timestamp: 2026-11-06T16:21:19.511339+00:00
source: agentmemory
session_id: local-b4c0c5ea0cd42343f37a9b2e9be66dd067f0fe4fbea2382d801d6c1ec6ab8fd7
importance: 6
confidence: 1
---
# Summary

The user executed a multi-stage test via SSH to validate the behavior of the wait-for-smb-nics.sh script. The script correctly handles both healthy and missing network interfaces and is properly integrated into the smbd systemd service unit via ExecStartPre.

## Facts
- Test 1: Script exits instantly (0.01s) when all NICs are present.
- Test 2: Script correctly handles missing NICs by timing out after SMB_NIC_TIMEOUT (3.04s) without failing the overall command.
- Test 3: systemctl restart smbd successfully executes both update-apparmor-samba-profile and wait-for-smb-nics.sh as ExecStartPre.
- Samba is listening on multiple IPv4 and IPv6 addresses on port 445.

## Concepts
- systemd ExecStartPre
- network interface availability
- Samba service management
- shell script timeout handling

## Files
- `/usr/local/sbin/wait-for-smb-nics.sh`
- `/usr/share/samba/update-apparmor-samba-profile`

_Importance: 6 · Confidence: 1_
