---
type: discovery
title: Historical Session: Reverse Proxy Debugging
description: Troubleshooting hermes.polymicro.net access
resource: agentmemory://observation/obs_mugawm64_20e4c0ad5a4c
tags: ["reverse proxy", "network routing", "domain resolution", "Proxmox VE", "discovery"]
timestamp: 2026-09-25T01:47:36.889734+00:00
source: agentmemory
session_id: 7fdc3902cca3
importance: 5
confidence: 1
---
# Summary

The retrieved session history describes a troubleshooting effort to fix routing and certificate issues for a reverse proxy setup. The user was unable to reach a specific domain through a local Proxmox VE server to a destination host.

## Facts
- User reported inability to access http://hermes.polymicro.net
- Routing path: hermes.polymicro.net -> pve.local (server) -> mini.local (hermes host)
- The session involved using a 'reverse-proxy-debug' skill and a probe script at /tmp/probe2.sh

## Concepts
- reverse proxy
- network routing
- domain resolution
- Proxmox VE

## Files
- `/tmp/probe2.sh`

_Importance: 5 · Confidence: 1_
