---
type: CommandRun
title: Checked nftables status and stale agentmemory paths
description: System firewall is enabled; iii-config.yaml contains macOS-style stale paths
resource: agentmemory://observation/obs_mxu8quax_499322dbcae4
tags: ["nftables", "firewall rules", "stale configuration path", "agentmemory", "commandrun"]
timestamp: 2026-12-19T09:55:01.737521+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

The command verified the host firewall configuration and inspected agentmemory configuration for stale macOS paths. nftables is enabled with the displayed rules, while iii-config.yaml still points state and stream storage at /Users/davec instead of Linux paths.

## Facts
- nftables service is enabled
- /etc/nftables.conf includes loopback-only, interface, port, SMB, SSH, HTTP/HTTPS, and DHCP firewall rules
- /opt/mcp/agentmemory/iii-config.yaml line 16 references /Users/davec/data/agentmemory/data/state_store.db
- /opt/mcp/agentmemory/iii-config.yaml line 37 references /Users/davec/data/agentmemory/data/stream_store
- No stale /Users/davec or /Volumes paths were found in start.sh or agentmemory.env

## Concepts
- nftables
- firewall rules
- stale configuration path
- agentmemory

## Files
- `/etc/nftables.conf`
- `/opt/mcp/agentmemory/iii-config.yaml`

_Importance: 5 · Confidence: 1_
