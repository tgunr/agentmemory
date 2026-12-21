---
type: CommandRun
title: Post-boot endpoint health check script discovered on pve.local
description: SSH command retrieved lines 58-62 of /usr/local/sbin/post-boot-check.sh
resource: agentmemory://observation/obs_mw50xvtu_194bfbd86aeb
tags: ["post-boot health check", "endpoint monitoring", "HTTP status code validation", "Proxmox VE", "shell script", "commandrun"]
timestamp: 2026-11-06T13:42:36.639735+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local extracted the endpoint-check portion of the post-boot-check.sh health script. It reveals six local services monitored by HTTP status on localhost, validating that the host verifies docmost, kb-wiki, redmine, qdrant, vert, and open-webui after boot with an 8-second curl timeout.

## Facts
- Script path: /usr/local/sbin/post-boot-check.sh on host pve.local
- Section "6. endpoints" starts at line 58 and iterates service mappings: 4000:docmost, 3003:kb-wiki, 3000:redmine, 6333:qdrant, 3002:vert, 8080:open-webui
- Check logic: curl -s -o /dev/null -w '%{http_code}' --max-time 8 http://127.0.0.1:$port/ ; HTTP 2xx/3xx marked ok, anything else marked bad
- SSH command exited with code 0 and returned the matched script lines successfully

## Concepts
- post-boot health check
- endpoint monitoring
- HTTP status code validation
- Proxmox VE
- shell script

## Files
- `/usr/local/sbin/post-boot-check.sh`

_Importance: 5 · Confidence: 1_
