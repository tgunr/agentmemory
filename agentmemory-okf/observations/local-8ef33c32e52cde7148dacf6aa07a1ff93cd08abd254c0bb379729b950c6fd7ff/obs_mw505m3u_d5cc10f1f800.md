---
type: CommandRun
title: Check network interface readiness and service endpoints on pve.local
description: Remote execution via SSH to verify systemd drop-ins and HTTP endpoint status
resource: agentmemory://observation/obs_mw505m3u_d5cc10f1f800
tags: ["systemd drop-in", "network carrier delay", "HTTP endpoint status", "ifupdown2", "commandrun"]
timestamp: 2026-11-06T13:20:37.670317+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

The command verified the existence of a network carrier wait script and checked the connectivity status of several localized services via HTTP. All services are responding, though redmine and pve-web are returning redirects (302/301).

## Facts
- systemd drop-in /etc/systemd/system/ifupdown2-pre.service.d/zzz-wait-nic-carrier.conf uses /usr/local/bin/wait-nic-carrier.sh
- Service includes a 180s TimeoutStartSec for the pre-start script
- HTTP endpoints: docmost (200), wiki (200), redmine (302), qdrant (200), vert (200), open-webui (200), pve-web (301)

## Concepts
- systemd drop-in
- network carrier delay
- HTTP endpoint status
- ifupdown2

## Files
- `/etc/systemd/system/ifupdown2-pre.service.d/zzz-wait-nic-carrier.conf`
- `/usr/local/bin/wait-nic-carrier.sh`

_Importance: 5 · Confidence: 1_
