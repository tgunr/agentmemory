---
type: CommandRun
title: FreePBX 17 remote install progress via SSH
description: SSH to 192.168.88.230 checking logs and apt/dpkg status
resource: agentmemory://observation/obs_mvzs4yrd_f1a74feb4ba6
tags: ["SSH remote execution", "apt-get", "dpkg", "FreePBX installation", "Asterisk package installation", "commandrun"]
timestamp: 2026-11-02T21:37:19.605882+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 5
confidence: 1
---
# Summary

SSH connected to root@192.168.88.230 to inspect FreePBX 17 installation progress. Remote logs show asterisk packages being unpacked, and process listing confirms apt-get and dpkg are actively running with force-overwrite options. The installation appears mid-package-unpack with significant dpkg-deb activity.

## Facts
- Local time: Mon Nov 2 15:37:19 CST 2026; remote time matches
- Install logs exist: /root/fpbx-install.log and /var/log/pbx/freepbx17-install-2026.11.02-15.12.45.log
- apt-get is installing asterisk-sounds-* with --ignore-missing and force-conf options
- dpkg is force-unpacking asterisk packages version 1.5-2.sng12 using --force-confdef --force-confold --force-confnew --force-overwrite
- Multiple dpkg-deb processes active, one consuming 170% CPU

## Concepts
- SSH remote execution
- apt-get
- dpkg
- FreePBX installation
- Asterisk package installation

## Files
- `/root/fpbx-install.log`
- `/var/log/pbx/freepbx17-install-2026.11.02-15.12.45.log`

_Importance: 5 · Confidence: 1_
