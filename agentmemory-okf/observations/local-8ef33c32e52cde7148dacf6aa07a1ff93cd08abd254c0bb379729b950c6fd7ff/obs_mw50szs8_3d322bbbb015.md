---
type: CommandRun
title: Post-boot health check on pve.local reports 4 endpoint failures
description: Executed via SSH with 400s timeout after 60s sleep
resource: agentmemory://observation/obs_mw50szs8_3d322bbbb015
tags: ["post-boot health check", "Proxmox VE monitoring", "ZFS pool monitoring", "HTTP endpoint monitoring", "commandrun"]
timestamp: 2026-11-06T13:38:48.482037+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

A post-boot health check was run remotely on pve.local via SSH after sleeping 60 seconds. The script checks seven categories: systemd units, ZFS pools, Proxmox cluster/VMs, services, containers, HTTP endpoints, and hardware guards. All infrastructure layers passed, but four HTTP endpoints are unreachable or erroring (docmost, kb-wiki, qdrant, open-webui), causing exit code 1.

## Facts
- Command: sleep 60; ssh pve.local 'sudo /usr/local/sbin/post-boot-check.sh; echo "exit=$?"' 2&>1
- Script path: /usr/local/sbin/post-boot-check.sh on host pve.local
- Result: 50 passed, 4 failed, overall exit code 1
- Failures: docmost :4000 HTTP 000; kb-wiki :3003 HTTP 500; qdrant :6333 HTTP 000; open-webui :8080 HTTP 000
- ZFS pools ONLINE: alpha, beta, dpool, home, rpool, tank, tmpool
- Services active: mariadb, php8.4-fpm, apache2, vnc, podman-restart, qdrant, open-webui
- Cluster guests with onboot=1: 1 (expected 0)

## Concepts
- post-boot health check
- Proxmox VE monitoring
- ZFS pool monitoring
- HTTP endpoint monitoring

## Files
- `/usr/local/sbin/post-boot-check.sh`

_Importance: 5 · Confidence: 1_
