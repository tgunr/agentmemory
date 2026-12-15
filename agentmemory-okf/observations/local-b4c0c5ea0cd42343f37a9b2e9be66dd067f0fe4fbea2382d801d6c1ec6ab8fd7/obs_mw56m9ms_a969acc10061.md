---
type: decision
title: Update Samba mount troubleshooting and reliability strategy
description: Patching knowledge base with permanent fix for SMB service startup failures
resource: agentmemory://observation/obs_mw56m9ms_a969acc10061
tags: ["Samba service management", "systemd ExecStartPre", "network race condition", "smb mount troubleshooting", "Proxmox networking", "decision"]
timestamp: 2026-11-06T16:21:32.352652+00:00
source: agentmemory
session_id: local-b4c0c5ea0cd42343f37a9b2e9be66dd067f0fe4fbea2382d801d6c1ec6ab8fd7
importance: 7
confidence: 1
---
# Summary

The Samba mount access documentation was updated to include a permanent architectural solution for race conditions where Samba starts before network interfaces are ready. This involves a custom polling script and a systemd drop-in configuration to ensure service stability.

## Facts
- The mount script was updated to log mount_smbfs stderr instead of swallowing it with 2>/dev/null.
- A permanent fix for Samba startup issues on Proxmox/PVE was implemented using a wait-for-nics script.
- Implementation includes /usr/local/sbin/wait-for-smb-nics.sh and a systemd drop-in at /etc/systemd/system/smbd.service.d/10-wait-nics.conf.
- The script polls SMB_IFACES (default: eno1 eno2 eno3 vmbr0) for IPv4 addresses before allowing Samba to start.
- The systemd drop-in uses ExecStartPre to ensure network availability, preventing Samba deadlocks.

## Concepts
- Samba service management
- systemd ExecStartPre
- network race condition
- smb mount troubleshooting
- Proxmox networking

## Files
- `/usr/local/sbin/wait-for-smb-nics.sh`
- `/etc/systemd/system/smbd.service.d/10-wait-nics.conf`

_Importance: 7 · Confidence: 1_
