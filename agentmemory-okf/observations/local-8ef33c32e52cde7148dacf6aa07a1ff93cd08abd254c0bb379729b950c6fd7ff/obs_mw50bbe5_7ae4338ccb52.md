---
type: CommandRun
title: Post-boot health check on pve.local passed 54/54
description: Deployed /tmp/post-boot-check.sh to pve.local and ran it as root
resource: agentmemory://observation/obs_mw50bbe5_7ae4338ccb52
tags: ["Proxmox VE", "ZFS", "systemd service checks", "Podman containers", "post-boot health check", "SSH/scp deployment", "commandrun"]
timestamp: 2026-11-06T13:25:03.723267+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

A post-boot verification script was deployed to the Proxmox host and executed successfully. All system, ZFS, cluster, service, container, endpoint, and hardware/config checks passed, confirming the host is healthy after boot.

## Facts
- Copied /tmp/post-boot-check.sh to pve.local:/tmp/ and installed it as /usr/local/sbin/post-boot-check.sh with mode 755.
- Execution returned exit=0 with RESULT: 54 passed, 0 failed.
- System checks passed for no failed units, ifupdown2-pre and networking active, default route present, and registry internet access.
- ZFS pools alpha, beta, dpool, home, rpool, tank, and tmpool are ONLINE; root is the only ZFS root mount; mysql dataset mounted at /var/lib/mysql; podman graphroot on dpool/containers; /alpha/data/qdrant present.
- Proxmox cluster services pve-cluster, pveproxy, pvestatd, pvescheduler, pve-firewall, pve-ha-crm, and pve-ha-lrm are active; /etc/pve mounted via pmxcfs; root SSH key authorized.
- Services mariadb, php8.4-fpm, apache2, vnc, podman-restart, qdrant, and open-webui are active; MariaDB answers with skip-ssl.
- Containers docmost_db_1, docmost_redis_1, docmost_docmost_1, kb_db_1, kb_kroki_1, kb_wiki_1, redmine-app, vert, watchtower, and qdrant are up; podman graphdriver is overlay.
- Endpoints docmost :4000, kb-wiki :3003, redmine :3000 returning 302, qdrant :6333, vert :3002, and open-webui :8080 responded successfully; hardware/config guards passed including WiFi module blacklisting, PVE hosts entry, and ZFS cache file.
- One guest had onboot=1, noted as INFO and expected 0 unless intentionally changed.

## Concepts
- Proxmox VE
- ZFS
- systemd service checks
- Podman containers
- post-boot health check
- SSH/scp deployment

## Files
- `/tmp/post-boot-check.sh`
- `/usr/local/sbin/post-boot-check.sh`

_Importance: 5 · Confidence: 1_
