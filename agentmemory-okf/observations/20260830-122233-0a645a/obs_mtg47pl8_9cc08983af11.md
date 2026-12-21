---
type: CommandRun
title: Downloaded llama.cpp master tarball via SSH
description: ssh pve.local curl retry loop to /tmp/llamacpp.tar.gz
resource: agentmemory://observation/obs_mtg47pl8_9cc08983af11
tags: ["GitHub archive download", "curl retry loop", "llama.cpp", "gzip compressed tarball", "SSH remote command execution", "commandrun"]
timestamp: 2026-08-30T18:00:34.886672+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

An SSH command to pve.local fetched the llama.cpp master branch archive using curl with resume support and a size-stability retry loop. The download completed successfully at 3,570,374 bytes and the file was confirmed as valid gzip compressed data. This retrieves the llama.cpp source for local build or inference use.

## Facts
- Downloaded https://github.com/ggml-org/llama.cpp/archive/refs/heads/master.tar.gz to /tmp/llamacpp.tar.gz on pve.local
- File size stabilized at 3,570,374 bytes after 2 curl attempts
- File identified as gzip compressed data; owned by davec:davec
- Download used curl -sL --max-time 60 -C - with up to 40 retry attempts, break on stable size
- Exit code 0, no errors

## Concepts
- GitHub archive download
- curl retry loop
- llama.cpp
- gzip compressed tarball
- SSH remote command execution

## Files
- `/tmp/llamacpp.tar.gz`

_Importance: 3 · Confidence: 1_
