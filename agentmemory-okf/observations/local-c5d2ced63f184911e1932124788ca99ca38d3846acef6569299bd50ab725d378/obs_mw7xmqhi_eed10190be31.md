---
type: CommandRun
title: Remote Samba smbd diagnostics via SSH
description: Checked smbd.service status and logs on root@10.1.2.1
resource: agentmemory://observation/obs_mw7xmqhi_eed10190be31
tags: ["Samba smbd service diagnostics", "NT_STATUS_INSUFFICIENT_RESOURCES", "systemd service status and drop-in overrides", "Samba log analysis /var/log/samba", "commandrun"]
timestamp: 2026-11-08T14:33:16.178438+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

An SSH diagnostic command was run against 10.1.2.1 to check Samba health. The smbd daemon is running and ready to serve connections, but log.mini is flooding with NT_STATUS_INSUFFICIENT_RESOURCES errors from smbd_smb2_request_error_ex, indicating resource exhaustion affecting SMB2 create operations. This matters because despite the service being up, clients are experiencing resource-related failures.

## Facts
- Executed SSH command to root@10.1.2.1 to inspect smbd service and /var/log/samba logs
- smbd.service is active (running) since 2026-11-08 08:09:31 CST, enabled preset, main PID 50073
- Systemd drop-in present: /etc/systemd/system/smbd.service.d/10-wait-nics.conf
- log.mini shows repeated NT_STATUS_INSUFFICIENT_RESOURCES errors in smbd_smb2_request_error_ex at smb2_create.c:393 and smb2_server.c:3341 around 08:33:16
- DCERPC endpoints lsarpc, samr, dssetup registered in log. around 08:32:18

## Concepts
- Samba smbd service diagnostics
- NT_STATUS_INSUFFICIENT_RESOURCES
- systemd service status and drop-in overrides
- Samba log analysis /var/log/samba

## Files
- `/usr/lib/systemd/system/smbd.service`
- `/etc/systemd/system/smbd.service.d/10-wait-nics.conf`
- `/var/log/samba/log.mini`
- `/var/log/samba/log.`

_Importance: 5 · Confidence: 1_
