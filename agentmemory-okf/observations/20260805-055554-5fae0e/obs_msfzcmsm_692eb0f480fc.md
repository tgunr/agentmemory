---
type: CommandRun
title: Diagnose Hermes 503s: webui not loaded in launchd, Apache returning 503
description: Local launchctl check plus remote Apache access/error logs on pve.root
resource: agentmemory://observation/obs_msfzcmsm_692eb0f480fc
tags: ["launchd service management", "macOS launchctl list", "Apache reverse proxy 503", "HTTP 503 Service Unavailable troubleshooting", "hermes webui backend", "SSH remote log inspection", "service worker versioning", "commandrun"]
timestamp: 2026-08-05T11:04:44.128862+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 7
confidence: 1
---
# Summary

The agent checked whether the Hermes webui backend was registered as a launchd service and pulled recent Apache access/error logs from the Proxmox host to explain the 503 storm. The webui is not loaded in launchd, and Apache is returning 503 for every proxied API route, indicating the upstream backend is down rather than a client-side problem. This points at restarting/loading the webui launchd service as the fix.

## Facts
- launchctl list | grep -i webui returned nothing: "WEBUI NOT LOADED in launchd"
- All Apache requests to https://hermes.polymicro.net returned HTTP 503 (961 bytes body, some 4585/4138/4586 bytes)
- Failing endpoints include /api/projects, /api/sessions?sidebar_source=webui&exclude_hidden=1, /api/settings, /api/crons/recent, /api/dashboard/status, /api/session/stream, /api/sessions/gateway/stream, /api/health/agent, /session/209ee33e5682, /favicon.ico, /sw.js?v=exp-v0.52.148
- Client source IP 192.168.88.1; browser is Chrome/151 on macOS 10.15.7; also curl/8.7.1 requests at 06:03:46/48 also got 503
- Environment used "experimental" frontend version exp-v0.52.148 (service worker sw.js)
- hermes-error.log contains proxy errors starting at Wed Aug 05 05:54:17 2026 (output truncated)
- Logs were fetched via ssh pve.root with BatchMode=yes and ConnectTimeout=8 from /var/log/apache2/hermes-access.log and /var/log/apache2/hermes-error.log

## Concepts
- launchd service management
- macOS launchctl list
- Apache reverse proxy 503
- HTTP 503 Service Unavailable troubleshooting
- hermes webui backend
- SSH remote log inspection
- service worker versioning

## Files
- `/var/log/apache2/hermes-access.log`
- `/var/log/apache2/hermes-error.log`

_Importance: 7 · Confidence: 1_
