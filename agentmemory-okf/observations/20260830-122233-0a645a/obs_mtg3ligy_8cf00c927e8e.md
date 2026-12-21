---
type: CommandRun
title: GitHub tarball download test via SSH to pve.local
description: Verified reachability and download speed for llama.cpp archives
resource: agentmemory://observation/obs_mtg3ligy_8cf00c927e8e
tags: ["GitHub archive download", "curl HTTP status code", "network connectivity test", "SSH remote command execution", "commandrun"]
timestamp: 2026-08-30T17:43:19.231068+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A diagnostic curl test was run over SSH to pve.local to check GitHub archive availability and download throughput for llama.cpp. The b0.3.0 tag tarball is unavailable (HTTP 404), while the master branch tarball is accessible and downloads at roughly 7 MB/s, confirming outbound internet and GitHub access from that host.

## Facts
- Executed over SSH on host pve.local
- Release tarball https://github.com/ggml-org/llama.cpp/archive/refs/tags/b0.3.0.tar.gz returned HTTP 404 with 14 bytes
- Master tarball https://github.com/ggml-org/llama.cpp/archive/refs/heads/master.tar.gz returned HTTP 200
- Master download: 37,086,866 bytes at ~7,107,569 bytes/s within 40s timeout
- curl used byte range 0-52428799 (first 50MB) and output to /dev/null

## Concepts
- GitHub archive download
- curl HTTP status code
- network connectivity test
- SSH remote command execution

## Files
- `pve.local`

_Importance: 4 · Confidence: 1_
