---
type: CommandRun
title: DNS probe script execution results
description: Ran bash /tmp/dns-probe.sh with 90s timeout
resource: agentmemory://observation/obs_muf7xw48_3d89b5de68f3
tags: ["DNS resolution", "HTTP 301 redirect", "Cloudflare", "commandrun"]
timestamp: 2026-09-24T07:36:51.411583+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 5
confidence: 1
---
# Summary

Executed /tmp/dns-probe.sh to probe DNS resolution and HTTP behavior for polymicro.net domain and subdomains. Results show apex uses Cloudflare IPs, while ollama/hermes/pve resolve to Google IPs with intermittent rotation, and apex HTTP redirects to https://pve.polymicro.net/.

## Facts
- Exit code 0, no errors
- Apex A records resolve to Cloudflare IPs 104.21.52.50 and 172.67.195.145 across 3 queries
- ollama, hermes, and pve records resolve to 64.239.109.1 and 98.96.55.218
- ollama resolution checked across 5 queries showing intermittent IP rotation
- Apex HTTP returns 301 Moved Permanently to https://pve.polymicro.net/ with Server: cloudflare

## Concepts
- DNS resolution
- HTTP 301 redirect
- Cloudflare

## Files
- `/tmp/dns-probe.sh`

_Importance: 5 · Confidence: 1_
