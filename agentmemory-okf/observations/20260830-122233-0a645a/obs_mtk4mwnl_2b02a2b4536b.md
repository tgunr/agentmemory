---
type: CommandRun
title: SSH port 9090 proxy health check on pve.local
description: Diagnostic command to identify service on port 9090 and verify proxy health
resource: agentmemory://observation/obs_mtk4mwnl_2b02a2b4536b
tags: ["port 9090 service discovery", "Cockpit web console health check", "Debian GNU/Linux 12 bookworm", "Proxmox VE remote administration", "commandrun"]
timestamp: 2026-09-02T13:23:28.589645+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command was executed on pve.local to determine what owns port 9090 and whether the proxy health endpoint responds. Port inspection tools (lsof/fuser) were unavailable, but curl received an HTML response from the Cockpit web console running on Debian 12, confirming a service is listening on port 9090 and responding with a login interface.

## Facts
- Ran ssh command against pve.local to check port 9090 ownership and proxy health
- lsof and fuser commands were unavailable on the remote host
- curl to http://127.0.0.1:9090/health returned an HTML Cockpit login page
- Remote OS is Debian GNU/Linux 12 (bookworm), hostname "pve"
- Response indicates Cockpit web console environment with is_cockpit_client=false and page.connect=true
- Page requires JavaScript; displays "Please enable JavaScript to use the Web Console" error

## Concepts
- port 9090 service discovery
- Cockpit web console health check
- Debian GNU/Linux 12 bookworm
- Proxmox VE remote administration

## Files
- `pve.local`

_Importance: 5 · Confidence: 1_
