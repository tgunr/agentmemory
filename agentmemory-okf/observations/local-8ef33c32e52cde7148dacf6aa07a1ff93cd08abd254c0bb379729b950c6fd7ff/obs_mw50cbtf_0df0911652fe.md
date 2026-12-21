---
type: Error
title: skill_manage create failed: missing 'name' field
description: devops skill creation for pve-post-boot-check
resource: agentmemory://observation/obs_mw50cbtf_0df0911652fe
tags: ["skill_manage", "devops", "PVE post-boot check", "post-boot-check.sh", "error"]
timestamp: 2026-11-06T13:25:50.927028+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

A skill_manage call to create a devops skill failed because the operations array entry was missing a required 'name' field. The skill content documents a PVE post-boot verification script covering ZFS, networking, cluster, services, containers, and endpoints for host 10.1.2.1.

## Facts
- Tool skill_manage returned error: operations[1] needs a 'name' (the skill it targets)
- Operation action was create, category devops
- Skill content name: pve-post-boot-check
- Skill describes a 54-point post-boot check for PVE host at 10.1.2.1
- Script location: scripts/post-boot-check.sh, install target /usr/local/sbin/post-boot-check.sh
- SSH target: pve.local as user davec with sudo NOPASSWD

## Concepts
- skill_manage
- devops
- PVE post-boot check
- post-boot-check.sh

## Files
- `scripts/post-boot-check.sh`
- `/usr/local/sbin/post-boot-check.sh`

_Importance: 5 · Confidence: 1_
