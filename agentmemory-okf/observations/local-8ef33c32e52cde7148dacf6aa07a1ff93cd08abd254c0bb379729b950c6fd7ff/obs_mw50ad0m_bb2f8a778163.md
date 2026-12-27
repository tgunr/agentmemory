---
type: file_write
title: Created post-boot-check.sh verification script
description: Read-only PVE host post-reboot health checker at /private/tmp/post-boot-check.sh
resource: agentmemory://observation/obs_mw50ad0m_bb2f8a778163
tags: ["Proxmox VE", "ZFS pool health", "post-boot verification", "Podman containers", "pmxcfs", "file_write"]
timestamp: 2026-11-06T13:24:19.172120+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

A new read-only bash script was created to verify a Proxmox VE host after reboot. It validates system services, ZFS pool health and mounts, cluster/VM state, MariaDB, Podman containers, and HTTP endpoints, reporting PASS/FAIL and exiting non-zero on any failure.

## Facts
- File written: /private/tmp/post-boot-check.sh (4191 bytes)
- Script is read-only; prints PASS/FAIL per item, exits 1 if any FAIL
- Expected ZFS pools: alpha beta dpool home rpool tank tmpool
- Expected containers: docmost_db_1, docmost_redis_1, docmost_docmost_1, kb_db_1, kb_kroki_1, kb_wiki_1, redmine-app, vert, watchtower, qdrant, open-webui
- Checks system units, ifupdown2-pre, networking, default route, internet, ZFS pool health, root mount shadowing, mysql dataset mount, podman graphroot, /etc/pve pmxcfs, pve services, mariadb, podman, qdrant, open-webui, container runtime, and HTTP endpoints
- Endpoints checked: 4000 docmost, 3003 kb-wiki, 3000 redmine, 6333 qdrant, 3002 vert, 8080 open-webui

## Concepts
- Proxmox VE
- ZFS pool health
- post-boot verification
- Podman containers
- pmxcfs

## Files
- `/private/tmp/post-boot-check.sh`

_Importance: 5 · Confidence: 1_
