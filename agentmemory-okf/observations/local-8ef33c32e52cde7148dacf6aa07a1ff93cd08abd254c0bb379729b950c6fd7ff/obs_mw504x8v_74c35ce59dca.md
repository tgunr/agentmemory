---
type: CommandRun
title: Inspect systemd networking.service unit and drop-in on pve.local
description: SSH command to view unit file, overrides, and effective dependencies
resource: agentmemory://observation/obs_mw504x8v_74c35ce59dca
tags: ["systemd unit overrides", "systemd drop-in configuration", "systemd service dependencies Requires Wants After", "Proxmox VE networking", "commandrun"]
timestamp: 2026-11-06T13:20:05.450784+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

An SSH diagnostic command to pve.local inspected the systemd networking.service unit and its drop-in override to understand dependency ordering. The 2026-11-06 drop-in intentionally removes the hard Requires on ifupdown2-pre.service so a carrier/helper failure will not take networking down, weakening it to Wants. Effective systemctl show confirms Requires=ifupdown2-pre.service system.slice and Wants=ifupdown2-pre.service network.target.

## Facts
- Ran ssh pve.local sudo systemctl cat networking plus systemctl show networking -p DropInPaths -p Requires -p Wants; exit code 0
- Base unit file at /usr/lib/systemd/system/networking.service has After=local-fs.target network-pre.target, Requires=ifupdown2-pre.service, Wants=network.target
- Drop-in override at /etc/systemd/system/networking.service.d/20-soft-helper.conf dated 2026-11-06 clears Requires= and sets Wants=ifupdown2-pre.service
- Drop-in comment notes a hard Requires on the carrier helper could take networking down with helper failure (eno1 down, no DHCP, no default route)
- Effective config: Requires=ifupdown2-pre.service system.slice; Wants=ifupdown2-pre.service network.target; DropInPaths includes the override

## Concepts
- systemd unit overrides
- systemd drop-in configuration
- systemd service dependencies Requires Wants After
- Proxmox VE networking

## Files
- `/etc/systemd/system/networking.service.d/20-soft-helper.conf`
- `/usr/lib/systemd/system/networking.service`

_Importance: 5 · Confidence: 1_
