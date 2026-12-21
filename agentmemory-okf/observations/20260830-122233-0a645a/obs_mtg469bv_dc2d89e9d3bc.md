---
type: CommandRun
title: Probe GitHub tarball size via HTTP range and wget spider
description: SSH to pve.local checking https://github.com/ggml-org/llama.cpp/archive/refs/heads/master.tar.gz
resource: agentmemory://observation/obs_mtg469bv_dc2d89e9d3bc
tags: ["HTTP range request", "Content-Range header", "wget --spider", "GitHub tarball", "commandrun"]
timestamp: 2026-08-30T17:59:27.159560+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

Attempted to determine the real download size of the llama.cpp master.tar.gz from GitHub using an HTTP range request (bytes 0-0) to elicit a Content-Range header, plus wget --spider as an alternative. The server responded with a 302 redirect and then a 200, but neither method exposed the total content length in the captured output, so the file size remains unknown. This matters for planning the download or transfer of the llama.cpp source archive on the Proxmox host pve.local.

## Facts
- Ran curl -sIL --max-time 30 -r 0-0 on the llama.cpp master tarball URL and grepped for content-range/content-length/HTTP
- Received HTTP/2 302 redirect with content-length: 0, followed by HTTP/2 200 with no Content-Range or Content-Length headers captured
- Ran wget --spider -S --max-time 30 on the same URL; no Length or Content-Length lines were captured
- Command exited with code 0 and no error

## Concepts
- HTTP range request
- Content-Range header
- wget --spider
- GitHub tarball

_Importance: 3 · Confidence: 1_
