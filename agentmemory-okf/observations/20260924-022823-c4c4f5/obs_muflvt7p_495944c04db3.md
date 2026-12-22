---
type: CommandRun
title: Network connectivity diagnostics over SSH
description: SSH to davec@192.168.88.128 testing IPs, hairpin, and TCP ports
resource: agentmemory://observation/obs_muflvt7p_495944c04db3
tags: ["network diagnostics", "TCP connectivity test", "hairpin NAT", "SSH remote execution", "curl --resolve", "commandrun"]
timestamp: 2026-09-24T14:07:08.960248+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 5
confidence: 1
---
# Summary

Network diagnostics were run over SSH to a local network host. While an HTTP request to hermes.polymicro.net resolved to 98.96.55.218 succeeded with a 302 redirect, direct TCP connectivity checks to that same address and port, plus other internal endpoints, all failed, suggesting asymmetric routing, firewall rules, or service-specific access rather than complete network isolation.

## Facts
- SSH connected to davec@192.168.88.128 with ConnectTimeout=8
- Host local IP: 192.168.88.128/24 (broadcast 192.168.88.255)
- Hairpin test to hermes.polymicro.net:443 via --resolve 98.96.55.218:443 returned HTTP 302 in 0.235883s
- TCP connect tests all FAILED: 98.96.55.218:443, 10.1.2.1:443, 192.168.88.7:8787, 10.1.2.7:8787
- nc -z -G 5 used with 5-second timeout for TCP tests
- Command exit code: 0

## Concepts
- network diagnostics
- TCP connectivity test
- hairpin NAT
- SSH remote execution
- curl --resolve

_Importance: 5 · Confidence: 1_
