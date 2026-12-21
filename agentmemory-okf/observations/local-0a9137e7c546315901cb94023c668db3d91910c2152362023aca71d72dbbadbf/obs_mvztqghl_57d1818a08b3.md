---
type: CommandRun
title: FreePBX update settings retrieved via SSH
description: SSH to root@192.168.88.230 queried FreePBX Builtin UpdateManager settings
resource: agentmemory://observation/obs_mvztqghl_57d1818a08b3
tags: ["FreePBX", "UpdateManager", "auto module updates", "SSH remote command execution", "commandrun"]
timestamp: 2026-11-02T22:22:01.973515+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 5
confidence: 1
---
# Summary

An SSH command was run against a remote FreePBX server to print the current update manager settings. The output shows automatic module and security module updates are enabled while system updates are disabled, with daily update checks and no notification emails configured. This is a read-only configuration inspection of the PBX update policy.

## Facts
- Connected via SSH to root@192.168.88.230 (ED25519 host key added)
- FreePBX config loaded from /etc/freepbx.conf
- system_ident: voip.carltontc.com
- auto_system_updates: disabled
- auto_module_updates: enabled
- auto_module_security_updates: enabled
- unsigned_module_emails: enabled
- update_every: 1, update_period: day
- notification_emails: empty
- Exit code 0, no errors

## Concepts
- FreePBX
- UpdateManager
- auto module updates
- SSH remote command execution

## Files
- `/etc/freepbx.conf`

_Importance: 5 · Confidence: 1_
