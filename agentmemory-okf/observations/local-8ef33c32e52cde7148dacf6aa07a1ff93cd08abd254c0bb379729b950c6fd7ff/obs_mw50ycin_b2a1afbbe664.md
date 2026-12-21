---
type: file_write
title: Wrote read-only PVE post-boot health check script
description: post_tool_call hook after write_file operation
resource: agentmemory://observation/obs_mw50ycin_b2a1afbbe664
tags: ["Proxmox VE", "ZFS", "systemd health checks", "Podman containers", "post-boot verification", "Bash scripting", "PVE cluster", "pmxcfs", "file_write"]
timestamp: 2026-11-06T13:42:58.267168+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

A read-only post-boot health check script for a Proxmox VE host was written to /private/tmp/post-boot-check-v2.sh. It validates systemd units, networking, ZFS pools/datasets, PVE cluster services, guest onboot configuration, MariaDB, system services, Podman containers, and local HTTP endpoints, printing PASS/FAIL per item and exiting non-zero if any check fails.

## Facts
- Script: /private/tmp/post-boot-check-v2.sh (4340 bytes written, verified=true, dirs_created=true)
- Purpose: read-only verification of a Proxmox VE host after reboot; prints PASS/FAIL per item, exits 1 on any failure
- Checks systemd failed units, ifupdown2-pre/networking, default route, internet to registry-1.docker.io
- Validates ZFS pools alpha beta dpool home rpool tank tmpool are ONLINE, root is sole ZFS mount on /, alpha/data/mysql and dpool/containers mount points, /alpha/data/qdrant/collections directory
- Checks /etc/pve (pmxcfs) mount and PVE services pve-cluster, pveproxy, pvestatd, pvescheduler, pve-firewall, pve-ha-crm, pve-ha-lrm; lists guests with onboot=1
- Validates mariadb, php8.4-fpm, apache2, vnc, podman-restart, qdrant, open-webui services and mariadb query response
- Checks Podman containers docmost_db_1, docmost_redis_1, docmost_docmost_1, kb_db_1, kb_kroki_1, kb_wiki_1, redmine-app, vert, watchtower, qdrant, open-webui are running; graphdriver overlay
- Polls HTTP endpoints 4000/docmost, 3003/kb-wiki, 3000/redmine, 6333/qdrant, 3002/vert, 8080/open-webui with retry grace for slow starters
- Lint status: skipped (no linter for .sh files)

## Concepts
- Proxmox VE
- ZFS
- systemd health checks
- Podman containers
- post-boot verification
- Bash scripting
- PVE cluster
- pmxcfs

## Files
- `/private/tmp/post-boot-check-v2.sh`

_Importance: 5 · Confidence: 1_
