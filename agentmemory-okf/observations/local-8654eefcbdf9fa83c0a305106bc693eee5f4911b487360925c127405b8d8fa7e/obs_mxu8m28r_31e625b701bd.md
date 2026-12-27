---
type: CommandRun
title: Verify nftables rules and agentmemory service health
description: Diagnostic check of firewall config and agentmemory endpoints
resource: agentmemory://observation/obs_mxu8m28r_31e625b701bd
tags: ["nftables firewall rules", "agentmemory service health", "loopback-only access control", "commandrun"]
timestamp: 2026-12-19T09:51:18.747874+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

Verified the host firewall configuration and agentmemory service. nftables enforces loopback-only access for the Hermes webapp on port 9120 and SSH on eno1 port 22. The agentmemory service is healthy with viewer on port 3113. The authenticated sessions endpoint returned no visible content, possibly empty or suppressed.

## Facts
- /etc/nftables.conf exists (5363 bytes); /etc/nftables.d directory does not exist
- Line 58: iifname != "lo" tcp dport 9120 counter drop comment "Hermes webapp loopback-only"
- Line 72: iifname "eno1" tcp dport 22 accept comment "SSH on eno1"
- agentmemory livez returned {"service":"agentmemory","status":"ok","viewerPort":3113,"viewerSkipped":false}
- Sessions endpoint curl produced no visible output in result

## Concepts
- nftables firewall rules
- agentmemory service health
- loopback-only access control

## Files
- `/etc/nftables.conf`

_Importance: 4 · Confidence: 1_
