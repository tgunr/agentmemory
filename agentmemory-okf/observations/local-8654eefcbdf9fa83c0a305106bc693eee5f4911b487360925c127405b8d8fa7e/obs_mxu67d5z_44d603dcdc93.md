---
type: CommandRun
title: Inspect worker compose ports and nftables rules
description: Checked iii HTTP worker config and firewall rule summary
resource: agentmemory://observation/obs_mxu67d5z_44d603dcdc93
tags: ["worker compose configuration", "nftables firewall", "CORS origins", "HTTP worker ports", "commandrun"]
timestamp: 2026-12-19T08:43:53.831003+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 3
confidence: 1
---
# Summary

Ran a combined inspection of the agentmemory worker compose file and filtered nftables rules. The output confirms the local HTTP and viewer ports plus CORS origins, while showing only SSH fail2ban rejection among the displayed firewall entries.

## Facts
- worker-compose.yaml configures the HTTP worker on host 0.0.0.0 port 3111 with a default timeout of 180000 ms.
- CORS allowed origins are localhost and 127.0.0.1 on ports 3111 and 3113.
- III_VIEWER_PORT is set to 3113.
- Displayed nftables rules include fail2ban SSH rejection on port 22 and accept policies for nat/mangle chains.
- No 3111/3113-specific drop or reject lines appeared in the displayed grep output.

## Concepts
- worker compose configuration
- nftables firewall
- CORS origins
- HTTP worker ports

## Files
- `/opt/mcp/agentmemory/data/compose/worker-compose.yaml`

_Importance: 3 · Confidence: 1_
