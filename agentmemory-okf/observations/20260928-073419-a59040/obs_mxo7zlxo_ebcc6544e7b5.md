---
type: discovery
title: Skill Discovery: self-hosted-services
description: Retrieving documentation for Podman deployment on pve.local
resource: agentmemory://observation/obs_mxo7zlxo_ebcc6544e7b5
tags: ["Podman deployment", "self-hosted services", "Cloudflare Tunnel", "HTTPS/TLS configuration", "container orchestration", "discovery"]
timestamp: 2026-12-15T04:47:14.124433+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'self-hosted-services' skill documentation. This provides the specific workflow for deploying containers using Podman on the pve.local host, including port discovery, volume mapping, and HTTPS configuration via Cloudflare Tunnels.

## Facts
- Target host: pve.local (root-only SSH, Podman 5.x installed, no Docker)
- Port management: Use `nextport` script (starts at 3000) to find available ports
- Data persistence: Use `/opt/<service>/data` for volume mounting
- HTTPS requirement: Services like Vaultwarden require HTTPS for Web Crypto API
- TLS options: Self-signed certificates via built-in service TLS or Cloudflare Tunnels for trusted HTTPS
- Cloudflare Tunnel config: Stored in `/etc/cloudflared/config.yml`

## Concepts
- Podman deployment
- self-hosted services
- Cloudflare Tunnel
- HTTPS/TLS configuration
- container orchestration

## Files
- `/usr/local/bin/nextport`
- `/etc/cloudflared/config.yml`
- `/root/.cloudflared/<uuid>.json`

_Importance: 5 · Confidence: 1_
