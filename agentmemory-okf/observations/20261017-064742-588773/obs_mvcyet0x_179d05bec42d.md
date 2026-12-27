---
type: CommandRun
title: Sanoid ZFS health and capacity check via SSH on pve.root
description: Remote monitoring of six ZFS pools on Proxmox VE host
resource: agentmemory://observation/obs_mvcyet0x_179d05bec42d
tags: ["ZFS pool monitoring", "sanoid", "capacity warning", "SSH remote execution", "commandrun"]
timestamp: 2026-10-17T22:14:14.381377+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

Ran remote sanoid health and capacity checks over SSH on pve.root. All six ZFS pools report ONLINE status, but pool beta is at 87% capacity triggering a WARNING. The command completed successfully with EXIT_OK.

## Facts
- Executed ssh pve.root running sanoid --monitor-health and --monitor-capacity; exit code 0
- All pools ONLINE: dpool 1%, home 32%, alpha 68%, rpool 52%, beta 87%, tank 50%
- Capacity WARNING issued for ZPOOL beta at 87% usage
- Workdir: /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- ZFS pool monitoring
- sanoid
- capacity warning
- SSH remote execution

_Importance: 5 · Confidence: 1_
