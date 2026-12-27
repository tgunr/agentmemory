---
type: CommandRun
title: Added max open files to Samba config via SSH
description: Remote config edit and smbd restart on 10.1.2.1
resource: agentmemory://observation/obs_mw7y73rt_a9d4037aa346
tags: ["Samba smb.conf configuration", "remote SSH config management", "systemd service restart", "commandrun"]
timestamp: 2026-11-08T14:49:06.506477+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 6
confidence: 1
---
# Summary

An SSH command remotely backed up and edited /etc/samba/smb.conf on host 10.1.2.1, adding max open files = 65536. The config was validated with testparm, smbd was restarted, and the service confirmed active. The restart triggered a smart approval.

## Facts
- SSH connected to root@10.1.2.1 with BatchMode and 5s connect timeout
- Backed up /etc/samba/smb.conf to smb.conf.hermes-bak4-YYYYMMDD-HHMM
- Inserted "max open files = 65536" after "hide dot files = no" in smb.conf
- testparm validated config: "Loaded services file OK", max open files = 65536, hide dot files = No
- systemctl restart smbd succeeded; service is active
- Command was auto-approved due to system service restart flag
- Exit code 0, no errors

## Concepts
- Samba smb.conf configuration
- remote SSH config management
- systemd service restart

## Files
- `/etc/samba/smb.conf`

_Importance: 6 · Confidence: 1_
