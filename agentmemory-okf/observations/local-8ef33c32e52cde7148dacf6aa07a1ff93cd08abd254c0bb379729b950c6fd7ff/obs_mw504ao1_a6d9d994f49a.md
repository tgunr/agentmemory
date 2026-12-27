---
type: CommandRun
title: Systemd dependency softened on pve.local via SSH
description: SSH command attempted to convert networking.service Requires to Wants for ifupdown2-pre.service
resource: agentmemory://observation/obs_mw504ao1_a6d9d994f49a
tags: ["systemd unit overrides", "Wants vs Requires dependencies", "systemctl daemon-reload", "SSH remote execution", "commandrun"]
timestamp: 2026-11-06T13:19:36.188983+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

An SSH command was executed on pve.local to soften a hard systemd Requires dependency on ifupdown2-pre.service for networking.service, preventing a failing carrier helper from taking down networking. The target directory did not exist so the tee write failed, but existing config already lists ifupdown2-pre.service in Requires alongside system.slice. A phpsessionclean override was removed, daemon-reload and reset-failed ran, and phpsessionclean is inactive while mariadb remains active.

## Facts
- SSH to pve.local attempted to write /etc/systemd/system/networking.service.d/20-soft-helper.conf replacing hard Requires with Wants=ifupdown2-pre.service
- tee failed: directory /etc/systemd/system/networking.service.d/ did not exist, so override file was not created
- Removed override file /etc/systemd/system/phpsessionclean.service.d/20-sandbox-off.conf
- Ran systemctl daemon-reload and reset-failed for phpsessionclean and networking services
- networking.service Requires currently shows: Requires=system.slice ifupdown2-pre.service
- phpsessionclean is inactive; mariadb is active after the command sequence
- Command was flagged for delete in root path and auto-approved by smart approval; exit code 0

## Concepts
- systemd unit overrides
- Wants vs Requires dependencies
- systemctl daemon-reload
- SSH remote execution

## Files
- `/etc/systemd/system/networking.service.d/20-soft-helper.conf`
- `/etc/systemd/system/phpsessionclean.service.d/20-sandbox-off.conf`

_Importance: 5 · Confidence: 1_
