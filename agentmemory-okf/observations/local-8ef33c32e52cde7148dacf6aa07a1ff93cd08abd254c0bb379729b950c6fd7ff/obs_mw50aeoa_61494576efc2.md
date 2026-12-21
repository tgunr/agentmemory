---
type: Error
title: Failed skill create: 'podman-storage' already exists
description: skill_manage batch aborted, rollback performed
resource: agentmemory://observation/obs_mw50aeoa_61494576efc2
tags: ["skill management", "podman storage", "graphroot migration", "zfs graphdriver", "hermes skills", "error"]
timestamp: 2026-11-06T13:24:21.317427+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 3
confidence: 1
---
# Summary

An attempt to create a new devops skill named 'podman-storage' via skill_manage failed because a skill with that name already exists at /Users/davec/.hermes/skills/devops/podman-storage. The entire batch was aborted and all changes were rolled back. The skill content documents Podman storage-layer troubleshooting including graphdriver selection on ZFS, graphroot migration, and container lifecycle recovery.

## Facts
- Skill name: podman-storage, category: devops, action: create
- Existing skill found at /Users/davec/.hermes/skills/devops/podman-storage
- Error: batch aborted, all touched skills rolled back, completed_before_failure: 0
- Failed skill version 1.0.1, author: Hermes Agent
- Content covers podman storage troubleshooting: graphdriver, graphroot, ZFS, volumes, systemd

## Concepts
- skill management
- podman storage
- graphroot migration
- zfs graphdriver
- hermes skills

## Files
- `/Users/davec/.hermes/skills/devops/podman-storage`

_Importance: 3 · Confidence: 1_
