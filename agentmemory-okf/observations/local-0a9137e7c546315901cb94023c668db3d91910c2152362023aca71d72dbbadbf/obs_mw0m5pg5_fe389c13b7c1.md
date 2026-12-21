---
type: CommandRun
title: Remote PBX status check via SSH
description: Queried Asterisk PJSIP and FreePBX on 192.168.88.230
resource: agentmemory://observation/obs_mw0m5pg5_fe389c13b7c1
tags: ["SSH remote command execution", "Asterisk PBX", "PJSIP", "FreePBX module management", "Linux system monitoring", "commandrun"]
timestamp: 2026-11-03T11:37:42.656196+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 3
confidence: 1
---
# Summary

Executed an SSH command to inspect a remote Asterisk/FreePBX system. The PJSIP layer shows no registered endpoints or registrations, while 113 FreePBX modules are enabled. The system has been up for nearly 15 hours with minimal load and is using about 30% of its available RAM.

## Facts
- Connected via SSH to root@192.168.88.230 (ED25519 host key added)
- PJSIP registrations: no objects found
- PJSIP endpoints: no objects found
- FreePBX enabled modules count: 113
- System uptime: 14 hours 47 minutes, 1 user, load average 0.01/0.03/0.05
- RAM used/total: 1203/3915 MB

## Concepts
- SSH remote command execution
- Asterisk PBX
- PJSIP
- FreePBX module management
- Linux system monitoring

_Importance: 3 · Confidence: 1_
