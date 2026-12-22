---
type: subagent
title: Updated pve-post-boot-check skill for VM 100 running requirement
description: Two patch operations applied to strengthen onboot guest validation
resource: agentmemory://observation/obs_mw51v01g_f5c333e1ac83
tags: ["Proxmox VE", "post-boot check", "onboot guest", "qemu-guest-agent", "balloon stats", "pve-guests", "subagent"]
timestamp: 2026-11-06T14:08:21.745008+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

Two patches were applied to the pve-post-boot-check skill. The cluster check was strengthened to fail if any onboot guest is not running rather than merely printing INFO. The known pending items section was updated to reflect that VM 100 VOIP autostarts via pve-guests and lacks a guest agent, so health is assessed via balloon stats instead of agent ping.

## Facts
- Two patch operations applied to pve-post-boot-check skill, both successful
- Cluster section now requires onboot guests to actually be running, not merely configured
- VM 100 VOIP (onboot: 1, 32G on local-zfs, bridge vmbr0, no guest agent) is critical phone server
- VM 100 autostarts via pve-guests; qm agent 100 ping fails by design due to missing qemu-guest-agent
- VM 100 health judged from qm status 100 --verbose balloon stats
- VM 116 intentionally left for later; dpool/podman kept as fallback

## Concepts
- Proxmox VE
- post-boot check
- onboot guest
- qemu-guest-agent
- balloon stats
- pve-guests

_Importance: 5 · Confidence: 1_
