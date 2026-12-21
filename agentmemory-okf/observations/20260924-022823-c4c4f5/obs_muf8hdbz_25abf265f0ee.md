---
type: CommandRun
title: DNS resolver check script executed
description: bash /tmp/resolver-check.sh
resource: agentmemory://observation/obs_muf8hdbz_25abf265f0ee
tags: ["DNS resolver", "network diagnostics", "nameserver", "polymicro.net", "commandrun"]
timestamp: 2026-09-24T07:52:00.185180+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 4
confidence: 1
---
# Summary

A diagnostic DNS resolver check script was run to compare name resolution across local LAN resolver (192.168.88.1), direct Cloudflare 1.1.1.1, authoritative DNS for polymicro.net, and an HTTP path via hermes. Results were consistent across resolvers, with the control path returning a 302 redirect status.

## Facts
- Configured nameservers observed: 192.168.88.1 (listed twice) and 1.1.1.1
- Direct 1.1.1.1 resolution returned IPs: 64.239.109.1, 98.96.55.218
- Authoritative resolution for polymicro.net returned: 98.96.55.218
- LAN resolver returned IPs: 64.239.109.1, 98.96.55.218
- Hermes via 1.1.1.1 path pinned to home IP returned HTTP status 302 (control)
- Command exited with code 0, no errors

## Concepts
- DNS resolver
- network diagnostics
- nameserver
- polymicro.net

## Files
- `/tmp/resolver-check.sh`

_Importance: 4 · Confidence: 1_
