---
type: CommandRun
title: DNS resolution check for Backblaze B2 endpoints via SSH
description: Ran from remote host root@10.1.2.1 using BatchMode SSH
resource: agentmemory://observation/obs_mw538bkp_cfbc90098ab1
tags: ["DNS resolution", "Backblaze B2", "SSH network diagnostics", "endpoint connectivity check", "commandrun"]
timestamp: 2026-11-06T14:46:42.837589+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

A DNS resolution check was performed from remote host 10.1.2.1 to verify Backblaze B2 API and storage endpoint connectivity. Three of four hostnames resolved successfully, but b2api.backblazeb2.com returned no IP, suggesting a potential DNS or connectivity issue with that endpoint.

## Facts
- SSH command executed against root@10.1.2.1 with BatchMode=yes, exit code 0
- Checked four Backblaze B2 hostnames: b2api.backblazeb2.com, api.backblazeb2.com, f001.backblazeb2.com, f002.backblazeb2.com
- api.backblazeb2.com resolved to 149.137.142.15 and 104.153.233.180
- f001.backblazeb2.com resolved to 104.153.233.181
- f002.backblazeb2.com resolved to 149.137.142.16
- b2api.backblazeb2.com returned no IP address

## Concepts
- DNS resolution
- Backblaze B2
- SSH network diagnostics
- endpoint connectivity check

_Importance: 5 · Confidence: 1_
