---
type: CommandRun
title: Download tool availability check on pve.local
description: SSH command checked for aria2c, axel, wget and existing llama.cpp archive
resource: agentmemory://observation/obs_mtg44wep_88f97da86c83
tags: ["aria2c", "wget", "axel", "SSH remote command execution", "parallel download", "commandrun"]
timestamp: 2026-08-30T17:58:23.756549+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

An SSH command to pve.local checked for download utilities and found only wget installed; aria2c and axel are missing. A prior download of llama.cpp master archive (/tmp/llamacpp.tar.gz, ~9.5MB) already exists on the remote host, indicating a previous transfer completed successfully.

## Facts
- aria2c is not installed on pve.local
- axel is not installed on pve.local
- wget is available at /usr/bin/wget on pve.local
- /tmp/llamacpp.tar.gz exists on pve.local, 9,568,256 bytes, dated Aug 30 12:55
- Command attempted a 4-connection aria2c test download of llama.cpp master.tar.gz but aria2c was unavailable

## Concepts
- aria2c
- wget
- axel
- SSH remote command execution
- parallel download

## Files
- `/tmp/llamacpp.tar.gz`

_Importance: 3 · Confidence: 1_
