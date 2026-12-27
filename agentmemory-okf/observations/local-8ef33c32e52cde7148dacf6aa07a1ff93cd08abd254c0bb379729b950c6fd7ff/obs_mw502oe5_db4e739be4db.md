---
type: CommandRun
title: Sandbox probe confirms mariadbd accessible in restricted systemd-run
description: SSH to pve.local, post-reboot verification with ProtectHome and ProtectSystem constraints
resource: agentmemory://observation/obs_mw502oe5_db4e739be4db
tags: ["systemd-run sandbox", "ProtectHome / ProtectSystem", "mariadbd binary", "サンドボックスプローブ", "commandrun"]
timestamp: 2026-11-06T13:18:20.665584+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 4
confidence: 1
---
# Summary

Ran a post-reboot sandbox probe over SSH to pve.local, launching a shell via systemd-run with ProtectHome=true and ProtectSystem=full. The binary /usr/sbin/mariadbd was found and the probe printed SANDBOX-OK, confirming MariaDB's server binary remains accessible even under strict systemd sandboxing.

## Facts
- SSH target: pve.local
- Command used systemd-run with ProtectHome=true and ProtectSystem=full
- /usr/sbin/mariadbd exists and is executable
- Sandbox probe returned SANDBOX-OK with exit code 0
- Probe executed after system reboot

## Concepts
- systemd-run sandbox
- ProtectHome / ProtectSystem
- mariadbd binary
- サンドボックスプローブ

## Files
- `/usr/sbin/mariadbd`

_Importance: 4 · Confidence: 1_
